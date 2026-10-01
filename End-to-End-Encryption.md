The server authorises [remote desktop](Remote-Desktop) sessions but cannot read or alter them (`peer::noise`, `protocol::e2e`):

- **Handshake.** `Noise_XX_25519_ChaChaPoly_BLAKE2s` (the `snow` crate), relayed by the server right after consent. The **viewer** makes a new X25519 key per connection and sends it with its viewer token; the server tells the agent which key belongs to the session it asked consent for (`SessionViewerKey`), and the agent completes the handshake with no other. The **agent** sends its enrolled certificate and a signature by the certificate's key over its agent id and Noise key; the viewer checks the chain against the CA it trusts, that the certificate names the agent it asked for, and the signature. `viewer::client::connect` only returns once this has succeeded.
- **Records.** Input, clipboard and direct-path signaling are sealed records (ChaCha20-Poly1305 under the handshake's per-direction keys, with explicit 64-bit counter nonces), relayed as opaque `Sealed` messages. The agent no longer accepts plaintext input or clipboard at all, so not even the server can inject keystrokes. Consent, the kill switch and "only granted sessions get input" are still enforced on the agent.
- **Video** is sealed **once** under a media key that the agent gives each viewer over its own session, so the relay can still fan one encode out. The relay reads only each frame's sequence number and keyframe flag (to start viewers on a keyframe), which the seal authenticates. The key changes whenever a viewer leaves.
- **Same keys on every path.** Nothing re-keys when the session moves between the relay and a [direct path](Direct-Connections); records carry their own nonces, and the receiver restores their order across the two paths.

## What the server still sees

What the server still sees: who is in a session with which agent, when, frame sizes and sequence numbers, and whether the session is relayed or direct. Server-side session recording is therefore impossible by design.

## Trust model

Trade-off: the server runs the CA that issues agent certificates and decides who may view, so it remains trusted for *authorisation*: a malicious operator could mint a certificate for an agent id and route a viewer to an impostor. What E2E removes is everything short of that: a compromised relay process, a tapped network path or a leaked traffic capture reveals nothing. Both ends must speak protocol 8: the server refuses older viewers ("update it") and refuses to connect viewers to older agents (which update themselves) rather than fall back to plaintext.
