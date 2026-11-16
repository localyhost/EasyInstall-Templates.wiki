# Script API

`script` steps are only for cases the fixed actions don't cover (e.g. one command per selected item). The panel runs
the code in a **sandbox**. There is no network, no shell and no access outside the server container. This repo only
contains the specification; the sandbox itself is implemented by the panel.

```yaml
- action: script
  name: Create default groups
  when: { field: default_groups, not_empty: true }
  runtime: js            # js | lua
  timeout: 30s           # optional
  code: |
    for (const group of options.default_groups) {
      console.run(`lp creategroup ${group}`);
    }
```

Always add a comment in the template explaining why a script is needed.

## Available API

Only these globals exist. All paths are relative to the server folder (no leading `/`, no `..`).

### `files`

| Call | Returns | Description |
|---|---|---|
| `files.read(path, { binary? })` | string (or bytes with `binary: true`) | read a file |
| `files.write(path, data)` | – | write a file (creates folders) |
| `files.exists(path)` | boolean | does the file exist? |

### `config`

| Call | Description |
|---|---|
| `config.get(file, path)` | read a value by dot path (`"storage.method"`) |
| `config.set(file, path, value)` | write a value by dot path (same as a `config` step with `mode: merge`) |

### `console`

| Call | Description |
|---|---|
| `console.run(command)` | send a console command (the server is started if needed) |

### `servers`

| Call | Description |
|---|---|
| `servers.linked(software)` | a linked server (e.g. the proxy of a network) with the same `files` API, or `null` |

### Read-only values

- `options`: the final option values (same as `{{ options.* }}`)
- `server`: `software`, `mc_version`, `memory`, `ip`, `port`

### Logging

`log.info(msg)`, `log.warn(msg)`, `log.error(msg)` → shown in the installation log.

### Output

`set(name, value)` → available afterwards as `{{ script.name }}` in later steps.

```js
const token = files.read("plugins/MyPlugin/token.txt").trim();
set("token", token);
```

## Rules

- The script must finish within `timeout` (default 10s).
- A thrown error fails the step and triggers `on_error`.
- Scripts must be idempotent where possible (running them twice must not break anything).
