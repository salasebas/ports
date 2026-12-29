# Ports

Ports is a menu bar app that shows the servers listening on your machine and stops the ones you don't need.

- Search by port, process ID, command, project name or folder.
- Check the memory and CPU use of each server.
- Open a server in your browser, copy its URL or stop it.
- Protect the servers that automatic clean up must never touch.
- Clean up development servers that are idle or whose folder is gone, by hand or automatically.
- Work from the keyboard, with a global shortcut to open the app.

## Supported systems

Ports runs on macOS and Linux.

## Run and build from source

There are no published releases yet. Install [Bun](https://bun.sh/) and the [Tauri 2 prerequisites](https://v2.tauri.app/start/prerequisites/) for your system, including Rust.

From the repository root, install dependencies and start Ports in development mode.

```sh
bun install --frozen-lockfile
bun tauri dev
```

For a release build, replace `bun tauri dev` with this command.

```sh
bun tauri build
```

## Settings

Ports keeps your preferences in `settings.json` and your port rules in `rules.json`, in its app data directory.

- macOS: `~/Library/Application Support/com.sebastiansala.ports/`
- Linux: `$XDG_DATA_HOME/com.sebastiansala.ports/` (defaults to `~/.local/share/com.sebastiansala.ports/`)

## License

MIT
