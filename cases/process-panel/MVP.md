# Process Panel MVP

Use the panel to find forgotten development servers, applications, and workers, identify which runs hold TCP ports, and stop an individual run.

See the [MVP architecture](ARCHITECTURE.md) for the agreed stack and the macOS verification criteria.

- Open the panel in a browser on the same Mac through [`localhost`](docs/adr/0002-serve-the-panel-on-localhost.md).
- Start the panel with one terminal command. The command starts the server and opens the browser. The server runs until the developer stops it from the terminal.
- [Discover existing runs](docs/adr/0001-discover-existing-runs.md) of Node.js development and application commands such as `npm run dev`, `npm start`, and `pnpm dev`, including workers without listening ports.
- Let the developer choose parent directories containing their source code. Automatically discover active projects under those directories.
- Group runs by project using the boundaries in the [glossary](GLOSSARY.md). Show the project name and path, each run's command and elapsed time, and its listening TCP ports.
- Include a process in a run only when it can be confidently attributed to that run. Omit ambiguous processes from the run list.
- Refresh the list every few seconds while the tab is open. Recheck the selected run immediately after a stop request.
- Stop one run at a time by requesting graceful termination of the processes confidently associated with it. If a process remains active, show that the run is still active.
