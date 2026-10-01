With `--metrics-listen` set (Compose: `127.0.0.1:9464`), the server serves Prometheus metrics in the OpenMetrics text format at `/metrics`, over plain HTTP and without credentials. Keep it on a private address. It shows activity levels, never agent ids, user names or content, and label values come from small fixed sets so the number of series stays bounded.

| Metric | Type | Labels |
| ------ | ---- | ------ |
| `rmm_agents_connected` | gauge | `transport` (`quic`, `websocket`) |
| `rmm_viewers_connected` | gauge | `transport` |
| `rmm_agents_registered` | gauge | |
| `rmm_connections_rejected_total` | counter | `reason` |
| `rmm_agent_heartbeats_total` | counter | |
| `rmm_enrollments_total` | counter | `result` |
| `rmm_relay_frames_received_total`, `rmm_relay_received_bytes_total` | counter | |
| `rmm_relay_frames_sent_total`, `rmm_relay_sent_bytes_total` | counter | |
| `rmm_relay_frames_dropped_total` | counter | (frames skipped for a lagging viewer) |
| `rmm_stream_viewer_delay_seconds` | histogram | (worst viewer delay reported to agents) |
| `rmm_viewers_by_path` | gauge | `path` (`relayed`, `direct`) |
| `rmm_session_path_changes_total` | counter | `path` (`relayed`, `direct`, `direct_failed`), as viewers report |
| `rmm_relay_sealed_records_total` | counter | (end-to-end sealed records relayed; never readable by the server) |
| `rmm_stun_requests_total` | counter | |
| `rmm_sessions_total` | counter | `mode`, `outcome` (consent) |
| `rmm_user_terminations_total` | counter | (Ctrl+F12) |
| `rmm_shells_open` | gauge | |
| `rmm_script_runs_total`, `rmm_script_agent_results_total` | counter | `status` |
| `rmm_file_transfer_bytes_total` | counter | `direction` |
| `rmm_logins_total` | counter | `result` |
| `rmm_permission_denied_total` | counter | `capability` (or `admin`) |
| `rmm_audit_entries_total` | counter | |
| `rmm_http_requests_total` | counter | `method`, `route` (template), `status` |
| `rmm_http_request_duration_seconds` | histogram | `method`, `route` |
| `rmm_db_connections`, `rmm_db_connections_idle` | gauge | |
| `rmm_build_info` | gauge | `version` |
