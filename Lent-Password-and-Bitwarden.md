The viewer's **Vault** tab has two ways to get a credential typed on the remote machine without the technician typing it (or, for a lent password, ever seeing it). Both work wherever the remote keyboard focus is, including the lock screen and UAC prompts, because the typing is done by the agent's system helper (see [The logon and lock screens](Remote-Desktop#the-logon-and-lock-screens)).

![Vault tab with Bitwarden results](images/viewer/01-vault-bitwarden.png)

## Lent password

For when the user is about to step away: ask them to type a password before they go, and have the agent type it for you later.

In the Vault tab, under **Lent password**:

- **Ask user** shows a prompt on the remote desktop naming you. It closes as declined after two minutes, and is not shown while the desktop is locked.
- **Type** has the agent type the stored password where the focus is.
- **Forget** discards it.

The tag beside the heading says whether one is held (`stored` or `none`).

<img src="images/agent/02-password.png" alt="The prompt the user sees" width="720">

Where it is kept:

- **On the user's PC only**, in the agent service (or the [quick assist](Quick-Assist) process), encrypted in memory with `CryptProtectMemory`. It is never sent to a viewer or to the server, and never written to disk.
- **Any connected technician** can have it typed.
- **Forgotten** when the last session ends, on Ctrl+F12, when the server connection drops, or when a technician presses Forget.

Audited as `credential.requested`, `credential.stored`, `credential.declined`, `credential.unavailable`, `credential.typed` and `credential.forgotten`. An agent only keeps a password once the server has asked for these reports, so nothing is kept unaudited. Needs agent 0.1.5 or later (protocol 12).

## Bitwarden

The Vault tab searches your own Bitwarden vault and has the agent type a **username**, **password** or **one-time code** (TOTP).

It uses Bitwarden's official command line client. Install [`bw`](https://bitwarden.com/help/cli/) and sign in once, in a terminal:

```sh
bw login          # self-hosted: `bw config server https://...` first
```

Then press `b` in the [TUI](Support-TUI) and type your master password. Every viewer started from then on has the vault unlocked. A viewer started before that (or after the vault was locked) shows an **Unlock vault** button instead, which asks for the master password for that window only.

![Vault locked, with a lent password stored](images/viewer/02-vault-locked-lent-password.png)

Using it:

1. Click the search field (or press **Ctrl+Alt+Shift+B**) so that keys go to it rather than to the remote machine.
2. Type part of an item's name and press **Enter**.
3. Pick an item with the arrow keys, the wheel or the mouse.
4. **Type username**, **Type password** or **Type TOTP** (**Ctrl+U**, **Ctrl+P**, **Ctrl+T**).

Once a value is typed the keyboard goes back to the remote machine, as it does with **Esc** or a click on the picture; the search and its results stay where they are.

What is kept, and where:

- **Your master password: nowhere.** It is passed to one `bw unlock`, in that process's environment (never on a command line), and wiped.
- **The session key** `bw unlock` returns: in the TUI's memory, and in the environment of the viewers it starts (`RMM_BW_SESSION`). It is never written to disk. `b` again locks the vault, as do signing out and quitting the TUI, and that ends the viewers' access too. (`bw lock` is not per program: it also locks the vault for a `bw` session in another terminal.)
- **Search results:** names, usernames and addresses only. A password or code is fetched from `bw` when you have it typed, sent to the agent [end-to-end encrypted](End-to-End-Encryption), and wiped. The server never sees it.
- **The audit log** records that it happened (`vault.typed`): who, on which agent, which kind, and the vault item's name. Never the value.

An agent types nothing the server cannot audit. Needs agent 0.1.6 or later (protocol 13); with an older agent the viewer says so and nothing is typed.

The viewer finds `bw` on `PATH`; `--bw PATH` (or `RMM_BW`, or `bw_path` in the TUI's config) names another.
