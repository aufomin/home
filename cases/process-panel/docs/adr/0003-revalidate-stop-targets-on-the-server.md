# Revalidate stop targets on the server

The browser selects a Run by its server-issued identifier. The local server resolves that Run against current macOS data and allows `SIGTERM` only for attributable processes whose PID, owner, and start time it can revalidate immediately before signaling. A browser snapshot can outlive a process, so the server makes the stop decision using current process identity and membership.
