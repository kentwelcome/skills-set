---
name: omp-browser-connections
description: "Lists live omp browser relay connections and identifies connected omp sessions. Use when asked which omp session Chrome or the omp browser extension is connected to, or to quickly diagnose a missing browser relay."
---

# List omp browser connections

Run the read-only snapshot below in Bash. It discovers live relay processes rather than assuming port `9224`. It does not open tabs, reconnect the extension, or change settings.

```bash
relay_pids=$(ps -axo pid=,comm=,args= | awk '$2 ~ /(^|\/)omp$/ && $0 ~ /[[:space:]]browser-relay([[:space:]]|$)/ {print $1}')
if [ -z "$relay_pids" ]; then
  echo 'No local omp browser-relay process found.'
fi
for pid in $relay_pids; do
  ports=$(lsof -nP -a -p "$pid" -iTCP -sTCP:LISTEN -Fn 2>/dev/null | awk '/^n.*:[0-9]+$/ {sub(/^.*:/, ""); print}' | sort -un)
  if [ -z "$ports" ]; then
    printf 'Relay PID %s: no TCP listener found.\n' "$pid"
    continue
  fi
  for port in $ports; do
    printf 'Relay PID %s, TCP port %s\n' "$pid" "$port"
    lsof -nP -a -iTCP:"$port" -sTCP:ESTABLISHED 2>/dev/null |
      awk -v port="$port" '$9 ~ ("->(127\\.0\\.0\\.1|\\[::1\\]):" port "$") && !seen[$2]++ {printf "  %s PID %s\n", $1, $2; found=1} END {if (!found) print "  No established loopback clients found."}'
  done
done
```

## Identify the session

- Chrome and omp clients on the same port connect to the same relay. The listener is a separate process: a connected omp client is not necessarily its owner. Report all connected omp PIDs, not only the most recent one.
- For each omp client PID, use `ps -p PID -o pid,ppid,tty,comm` and `lsof -a -p PID -d cwd -Fn` to identify its terminal and project. Compare with the PID of the current session if the user asks whether it is connected.
- For a verified `herdr-tui` runtime, use `herdr pane list` to find candidate panes for that project, then `herdr pane process-info --pane PANE_ID` to match the client PID against the foreground processes or process group. Report the pane ID and displayed session title. Do not identify a pane from its working directory alone.
- If no TCP listener appears, say what the snapshot did and did not find. For a running relay without a TCP listener, check `lsof -nP -a -U -p PID` for Unix sockets. To check whether this session can resolve its configured relay (including non-TCP or remote configurations), try `await browser.targets({app: "relay"})` in eval and report only success or the discovery error, never tab URLs or titles. A successful discovery check is not a list of connected sessions.

Example: `Chrome → relay :9224 (PID 12345) ← omp PID 23456, pane w1:p2`. If you can't map a PID to a pane or distinguish a browser connection from other clients, label that part unverified.
