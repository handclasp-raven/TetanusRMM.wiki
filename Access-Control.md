The **role** says what kind of thing a user may do; for support engineers, **grants** say where:

| Role | Sees | May do |
| ---- | ---- | ------ |
| `admin` | every agent | everything, including managing users, grants and groups |
| `support_engineer` | only agents a grant covers | only what those grants allow |
| `auditor` | every agent, and the audit log | nothing: read-only |

In the [TUI](Support-TUI), admins manage users with `u` and a support engineer's grants with `a` on that screen.

![Users and roles in the TUI](images/tui/11-users-and-roles.png)

## Grants and capabilities

A **grant** gives one support engineer a set of **capabilities** on one agent, on every agent in one group, or on all agents:

| Capability | Allows |
| ---------- | ------ |
| `desktop` | Remote desktop: viewer tokens, and so input and clipboard |
| `shell` | Interactive shell |
| `script` | Script runs |
| `file_transfer` | Upload and download |

Grants add up and there are no deny rules. A group grant follows the group's membership as it changes, and an all-agents grant covers agents enrolled later. Access is checked when a viewer token is minted *and* when it is used, so revoking a grant stops a session that hasn't started yet. A multi-agent script run needs `script` on every target; otherwise nothing runs. Agents a user cannot see don't exist for them (404, and absent from the agent list), and every refusal is audited as `permission.denied`.

![A support engineer's grants](images/tui/12-access-grants.png)

## Agent groups

**Groups** are named sets of agents; an agent can be in any number of them. Use them to grant access to many agents at once, to run a script on a whole group (`"group_ids"` in `/api/script-runs`), and to have new agents join groups as they enroll (`"group_ids"` on an enrollment link, admins only, since membership extends grants).

## Upgrading

The migration gives every existing support engineer an all-agents grant with every capability, so nobody is locked out; narrow them from there. Engineers created afterwards start with no access.

## Example

```bash
# A group, and a support engineer who may view and script its machines:
curl … -d '{"name":"Branch office","agent_ids":["agt-1","agt-2"]}' https://…/api/groups
curl … -d '{"user_id":7,"group_id":1,"capabilities":["desktop","script"]}' https://…/api/grants
```

The full set of user, grant and group endpoints is in [HTTPS API](HTTPS-API).
