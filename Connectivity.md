Agents and viewers connect to the server over **QUIC** (UDP) by default: TLS 1.3, multiplexed streams, and connection migration across network changes. Some networks block outbound UDP, so the server also accepts the same protocol over a **WebSocket on TLS/TCP**:

- **Same port number, TCP.** The server listens for it on `--ws-listen` (default `0.0.0.0:4433/tcp`, next to QUIC on `4433/udp`), so one `host:port` reaches both. It can be published elsewhere (e.g. `443`); tell clients with `--ws-server`.
- **Same security.** The TLS layer uses the same server certificate and the same client-certificate check as QUIC (mutual TLS for agents), and the server runs the same code on the connection once it is up.
- **Same streams.** `transport::mux` carries QUIC-like bidirectional and unidirectional streams over one WebSocket, with per-stream flow control (256 KiB windows, so a stalled video or file stream never holds up the others), and the control stream's frames jump the queue ahead of bulk data. Heartbeats, video, input, shells, scripts and file transfers all work unchanged.
- **Automatic.** In `auto` mode (the default) a client tries QUIC for 5 s, then the WebSocket. An agent that had to fall back tries the WebSocket first for the next hour, so reconnects are quick, then gives QUIC another chance. A server that *refuses* a client (bad certificate or token) is not retried on the other transport.

Force one with `--transport quic|websocket|auto` (`RMM_TRANSPORT`); agents store their transport settings with the credential at enrollment. `GET /api/agents` shows each agent's `transport`, and the TUI marks fallback agents `online (ws)`.

## Trade-offs

Trade-offs on the fallback: it is TCP, so a lost packet stalls every stream behind it (head-of-line blocking), and it cannot migrate: a network change drops the connection and the agent reconnects. Use QUIC wherever UDP is allowed.

Related settings: [Configuration](Configuration) (`RMM_WS_LISTEN`, `RMM_NO_WEBSOCKET`, `RMM_WS_PORT`, `RMM_TRANSPORT`, `RMM_WS_SERVER`).
