Once a [remote desktop](Remote-Desktop) session is up on the relay, the viewer tries to reach the agent directly (`peer::gather`, `peer::direct`):

1. **Candidates.** Each side binds a fresh UDP socket and gathers *host* candidates (its interface addresses) and a *server-reflexive* one: its public address as the server's STUN responder (`--stun-listen`, default `0.0.0.0:3478/udp`) sees it. No TURN: the relay is the fallback.
2. **Signaling** goes over the sealed session (see [End-to-End Encryption](End-to-End-Encryption)): the viewer's `DirectOffer` (candidates, and the SHA-256 of a self-signed certificate made for this attempt), then the agent's `DirectAnswer`.
3. **Hole punch.** Before answering, the agent sends a few packets to each viewer candidate with a **TTL of 2**: enough to open its own NAT, not enough to reach the viewer's NAT (which, if it tracks unsolicited packets as Linux does, would otherwise reserve the port pair and remap the viewer's traffic). The viewer's QUIC handshake then opens its own NAT and passes through the agent's.
4. **Direct QUIC**, mutually authenticated: each side pins the other's certificate hash from the sealed signaling. The viewer tries every agent candidate at once; the first to connect wins.
5. **Seamless switch.** The agent sends video down both paths; the viewer merges them by sequence number (`peer::merge`), so no frame is lost or repeated and no keyframe is needed. It then tells the agent (which stops sending through the relay once every viewer is direct) and the server (which stops forwarding to it, and records the path).
6. **Fallback.** If the direct path drops (6 s without packets, keep-alives every second), both sides return to the relay, which restarts the viewer on a keyframe; the session is unchanged. The viewer tries again after 10 s, up to three times. A failed attempt is not retried.

## When it works

This works through ordinary home and office NATs (which keep a socket's public port the same whoever it sends to). Behind a symmetric NAT, or with UDP blocked, the attempt fails and the session stays on the relay, which is a permanent fallback rather than a scaffold. [Adaptive bitrate](Adaptive-Bitrate) keeps working: viewers on a direct path acknowledge frames to the agent, which judges their delay itself.

## Turning it off and observing it

Turn it off for everyone with `--no-direct` on the server (no STUN responder either), or per viewer with `viewer --no-direct`. The viewer's title shows `encrypted, relayed` or `encrypted, direct`. The server records only the path, never content: `session.path` audit entries (`direct`, `relayed`, `direct_failed`), the final path in `viewer.disconnect`, and the `rmm_viewers_by_path` / `rmm_session_path_changes_total` [metrics](Metrics).
