# Process Panel MVP architecture

## Local web application

A terminal command starts the [local Node.js web app](docs/adr/0004-use-nodejs-and-typescript-for-the-local-web-app.md) on a loopback address and opens the page. A local JSON file stores the configured source directories. The current process snapshot supplies the run list.

The browser fetches the list every few seconds and sends the selected run's server-issued identifier when the developer requests a stop. Each stop request carries a token issued when the panel starts. The server requires that token and the panel's own origin.

## Discovery and stop

A macOS module owns process inspection and signaling. Start by verifying `ps` for process listings and `lsof` for working directories and listening TCP ports. The server uses process ancestry to identify independent runs and working directories to resolve their projects. It attaches listening ports to the runs it has already identified. A worker can be identified without a listening port.

The server resolves and revalidates stop targets before the macOS module delivers `SIGTERM`. The [stop decision](docs/adr/0003-revalidate-stop-targets-on-the-server.md) defines when the server may send a signal. The server checks the selected run again immediately afterward and reports whether any known members remain active.

## macOS verification

- On a normal macOS session, start two independent runs in one project before opening the panel. Across the fixtures, cover `npm run dev`, `npm start`, and `pnpm dev`, a TCP server, and a worker with no listening port. Verify that the available process data distinguishes the runs and identifies the server's port.
- Verify that stopping one run leaves the other running. Check that a process exit between list and stop leaves a stale target ineligible, and that a surviving member keeps the run visible as active.
- Check that the process inspection can reliably revalidate PID, owner, and start time immediately before signaling. If `ps` and `lsof` cannot supply sufficient identity data, evaluate a small `libproc` module for that check.

The initial environment check confirmed that `lsof` could read a working directory and same-user TCP listeners. The agent sandbox blocked `ps`, so the checks above remain pending.
