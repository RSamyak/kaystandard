# Nilaya

Applies to a nilaya.  `app.md` also applies.

No template yet.

- Every supported desktop platform has a double-clickable launcher.  It checks prerequisites, reuses a running server, prepares or reuses the build, starts the app, and opens its interface.
- A fixed port and a health endpoint that reports its version.  The launcher asks it before starting anything.
- An HTTP interface binds `127.0.0.1` by default.
- Records in one folder the app is told.  Binaries in `tools/`.
- Stops when the window closes or the user says so.  No heartbeats, idle shutdown, or port hunting.
- Build output is ignored.  The launcher may keep the last good build.
