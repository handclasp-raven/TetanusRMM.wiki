Every heartbeat carries a health sample, collected with `sysinfo`:

- CPU %: whole machine, since the previous sample
- used/total RAM
- used/total bytes of the system disk (`%SystemDrive%`, or `/`)
- uptime

The server stores the latest values on the agent's row (`cpu_percent`, `mem_used_bytes`, `mem_total_bytes`, `disk_used_bytes`, `disk_total_bytes`, `uptime_secs`, `telemetry_at`). `GET /api/agents` returns them.

## History

Besides the latest values, the server keeps heartbeat telemetry as history: one sample per agent per 30 s, for 24 hours (`agent_telemetry`). `GET /api/agents/{id}/telemetry` serves it to anyone who can see the agent: `{step_secs, samples: [{ts, cpu_percent, mem_used_bytes, mem_total_bytes, disk_used_bytes, disk_total_bytes}]}`, oldest first. `?minutes=N` asks for the last N minutes (default 60); `?since=<timestamp>` only for samples taken after it, to add to ones already fetched.

The TUI's **stats panel** (`p`) draws it: a strip under the agent table with the selected agent's CPU, memory and system disk graphed over the last hour, plus uptime, sessions, signed-in users and fixed disks. The figures come from the agent list, so they appear at once; history is fetched only once the selection rests on an agent, is cached per agent and refreshed incrementally. Hidden, the panel fetches nothing.

![The stats panel under the agent table](images/tui/01-agents-and-stats.png)

## Protocol versions

This changed the wire format, so the protocol version became 2. (It is 6 now: remote shell, scripts and file transfer need agents at version 5.) Phase 1–3 agents can't talk to this server until they update, which they still can, because updates go over HTTPS.

### Hostname (protocol 6)

Agents at protocol 6 also report their **hostname** once per connection (`Message::AgentInfo`, sent after `DeviceInfo`), stored as `agents.hostname`. Older agents keep working and show no hostname until they update.

### Status (protocol 9)

Agents at protocol 9 also report their **status**: who is signed in (every Windows session with a user, console or remote desktop, as `DOMAIN\user`; utmpx logins elsewhere) and their own address on the route to the server (the LAN address behind NAT). The server asks for it with `EnableStatusReports` right after `Hello`, and only asks agents at version 9 or later; the agent then sends `AgentStatus` at once and again whenever it changes (checked every heartbeat interval). An agent never sends it unasked, so a new agent still works with an older server. The server cleans the names (control characters, at most 32 names of 256 bytes) and stores them as `agents.logged_in_users` and `agents.local_ip`. It also records the address it sees the agent connect from as `agents.remote_ip` (the public address behind NAT; behind Docker's userland proxy it is the proxy's address). All three keep their last value while the agent is offline, and are `null` until known.

## Live state

`GET /api/agents` adds live state from the relay to each row: `online` (connected right now), `viewer_sessions` (remote-desktop viewers watching) and `shell_sessions` (interactive shells open).
