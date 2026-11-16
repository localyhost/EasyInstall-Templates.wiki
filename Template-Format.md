# Template Format (version 1)

One template per folder: `templates/<id>/template.yaml`. The folder name is the template ID (`^[a-z0-9][a-z0-9-]*$`).
Folders starting with `_` (e.g. `_starter`) are starters and are not part of the index.

Every file starts with this line, so VS Code (YAML extension) offers autocompletion:

```yaml
# yaml-language-server: $schema=../../schema/template.schema.json
```

The schema is strict: unknown fields are errors everywhere, including inside steps and options.

## Top level

| Field | Required | Content |
|---|---|---|
| `schema` | yes | always `1` |
| `match` | yes | link to the store entry |
| `meta` | yes | internal info |
| `requirements` | no | server software, MC version, Java |
| `groups` | no | sections of the form |
| `options` | no | form fields |
| `bundle` | no | additional plugins |
| `steps` | yes | installation flow (at least 1 step) |
| `uninstall` | no | uninstallation flow |
| `variants` | no | path replacements per server software |
| `on_error` | no | `rollback` (default), `stop`, `continue` |
| `test` | no | values for the automated install test; panels ignore it |

## `match`

```yaml
match:
  modrinth:
    project_id: wKkoqHrH        # exactly 8 alphanumeric characters, NOT the slug
    loaders: [paper, velocity]  # optional
  spigot:
    resource_id: 28140          # integer ≥ 1
  prefer: modrinth              # modrinth | spigot, if both exist
```

At least `modrinth` or `spigot` is required. Allowed software values everywhere:
`paper, purpur, spigot, folia, velocity, bungeecord, waterfall, fabric, forge, neoforge, quilt`.

## `meta`

```yaml
meta:
  enabled: true           # required; only enabled templates are in the index
  maintainer: "name"      # required
  tested_with: "2.4.1"    # required; the plugin version the template was tested with
  updated: 2026-11-16     # optional, YYYY-MM-DD; validate warns after 180 days
  notes: "..."            # optional
```

## `requirements`

```yaml
requirements:
  software: [paper, purpur]
  mc: ">=1.20.5 <1.22"    # space-separated: >=, >, <=, <, =
  java: ">=17"
```

## `groups`

```yaml
groups:
  - id: bedrock           # ^[a-z][a-z0-9_]*$
    label: Bedrock
    icon: smartphone      # optional icon name for the frontend
    collapsed: false      # optional
    advanced: false       # optional, only visible in expert mode
```

## `options`: shared fields

```yaml
- key: floodgate_enabled      # required, unique, ^[a-z][a-z0-9_]*$
  type: switch                # required
  label: Install Floodgate    # required
  description: "..."          # optional
  group: floodgate            # optional, must exist in groups
  default: true               # optional, type must match the field type
  required: false
  advanced: false
  show_when: { ... }          # condition: hidden otherwise
  enable_when: { ... }        # condition: greyed out otherwise
  disabled_hint: "..."        # tooltip while greyed out
```

Rules:

- A hidden or greyed-out field is not saved and not checked as `required`. Steps then use its `default`.
- Dependencies across several levels are allowed; **cycles are forbidden**.

## Field types

Only the extra fields listed for a type are allowed (`*` = required).

| Type | UI | Extra fields | Value / default |
|---|---|---|---|
| `switch` | toggle | – | boolean |
| `slider` | slider | `min`*, `max`*, `step`, `unit` | number |
| `number` | number input | `min`, `max`, `step`, `unit` | number |
| `text` | input | `placeholder`, `min_length`, `max_length`, `pattern`, `preview: mc-color` | string |
| `textarea` | multi-line | `rows`, `max_length`, `preview: mc-color` | string |
| `secret` | password | `generate` (button "generate random"), `min_length` | string |
| `select` | dropdown | `options`* | one value from options |
| `radio` | choice tiles | `options`* (with `description`, `icon`) | one value from options |
| `multiselect` | checkboxes/chips | `options`*, `min`, `max` | array of option values |
| `list` | list with "+" | `item_type` (`string`/`number`), `max_items` | array |
| `allocation` | port picker | see below | object, **no default** |
| `world` | worlds of the server | `allow_multiple` | string or array |
| `info` | hint box | `style`* (`info`/`warning`) | **no value, no default, no required** |

Choice entries: `{ value, label, description?, icon? }`; `value` is a string, number or boolean.

```yaml
- { key: pvp, type: switch, label: PvP, default: true }

- { key: radius, type: slider, label: Range, min: 8, max: 128, step: 4, unit: blocks, default: 48 }

- { key: max_homes, type: number, label: Max homes, min: 1, max: 50, default: 3 }

- key: motd
  type: text
  label: MOTD
  max_length: 64
  pattern: "^[^\\n]*$"
  preview: mc-color

- { key: rules, type: textarea, label: Rules, rows: 6, max_length: 2000, preview: mc-color }

- { key: rcon_password, type: secret, label: RCON password, generate: true, min_length: 12 }

- key: language
  type: select
  label: Language
  default: en
  options: [{ value: en, label: English }, { value: de, label: German }]

- key: storage
  type: radio
  label: Storage
  default: h2
  options:
    - { value: h2, label: Local, description: No setup needed, icon: hard-drive }
    - { value: mysql, label: MySQL, icon: database }

- key: groups
  type: multiselect
  label: Create groups
  max: 3
  default: [vip]
  options: [{ value: vip, label: VIP }, { value: admin, label: Admin }]

- { key: blocked_words, type: list, label: Blocked words, item_type: string, max_items: 20 }

- { key: worlds, type: world, label: Worlds, allow_multiple: true }

- { key: hint, type: info, style: warning, label: Bedrock players need a Java account. }
```

### `allocation`

```yaml
- key: bedrock_port
  type: allocation
  label: Bedrock port
  protocol: udp              # required: tcp | udp | both
  mode: select_or_create     # required: select | create | select_or_create
  prefer_port: 19132         # optional, 1–65535
  exclude_primary: true      # the main port cannot be selected
  unique: true               # not already used by another plugin
  label_on_create: Geyser    # name of a newly created allocation
  required: true
```

- `select`: dropdown with the customer's free allocations
- `create`: the panel creates a new one automatically; the customer selects nothing
- `select_or_create`: dropdown plus an entry "create new port"

The value is an object `{ id, ip, alias, port, protocol, created }`, used in steps as `{{ options.bedrock_port.port }}`.
`created: true` means the panel created the allocation and may release it on uninstall.

Every allocation must be allocated in `steps` (`allocate`) and released in `uninstall` (`release`).

## Conditions

Fixed structure, no free expressions:

```yaml
{ field: x, is: true }
{ field: x, in: [a, b] }
{ field: x, gt: 3 }          # also gte, lt, lte
{ field: x, not_empty: true }
{ all: [ ...conditions ] }
{ any: [ ...conditions ] }
{ not: condition }
```

A simple condition has **exactly** `field` plus **one** operator. `field` can be:

- an option key (not of type `info`)
- `server.software`, `server.mc_version`, `server.memory`, `server.ip`, `server.port`
- `bundle.<id>` (whether a bundle plugin is installed)

## `bundle`

```yaml
bundle:
  - id: floodgate
    match: { modrinth: { project_id: bWrNNfkb } }
    when: { field: floodgate_enabled, is: true }   # optional
```

`main` and `bundle` are reserved IDs.

## Placeholders

Available in string values of steps:

- `{{ options.<key> }}` and `{{ options.<key>.<field> }}` (allocations only)
- `{{ server.<field> }}` (`software`, `mc_version`, `memory`, `ip`, `port`)
- `{{ script.<name> }}`: values a `script` step set with `set()`

There is **no** logic in placeholders (no `?:`, no `&&`). Branching only works with `when`.

**Types:** if a string consists of exactly one placeholder (`"{{ options.port.port }}"`), the value keeps its type
(number, boolean, list). Otherwise it is inserted as text (`"{{ options.host }}:{{ options.port }}"`).

## Steps

Every step has `action`, optionally `name` and `when` (a condition). Paths are **always relative to the server
folder**, without a leading `/` and without `..`. `timeout` has the format `^[0-9]+(s|m)$`.

| Action | Required | Optional | Purpose |
|---|---|---|---|
| `install` | `target` (`main`, `bundle` or a bundle ID) | – | download the plugin; the panel picks the version via the API |
| `first_start` | `wait_for` (path) | `timeout` | start the server until the file exists, then stop it |
| `config` | `file`, `values` | `format`, `mode` | write values; keys in `values` are dot paths |
| `file` | `from` (relative to `templates/<id>/files/`), `to` | `overwrite` | copy a file from the template |
| `allocate` | `option` (key of an allocation) | – | create or reserve the allocation |
| `release` | `option` | – | release it, only if `created: true` |
| `command` | `command` | – | console command |
| `restart` | – | – | restart |
| `reload` | – | `command` | reload the plugin (without `command`: restart) |
| `wait` / `verify` | `log_contains` or `file_exists` | `timeout` | wait for / verify success |
| `delete` | `paths` (array) | `ask` (ask the customer) | delete |
| `script` | `runtime` (`js`/`lua`), `code` | `timeout` | special cases, see [Script API](Script-API) |

`config.format`: `yaml, json, properties, toml, hocon, env` (default: from the file extension).
`config.mode`: `merge` (default; keeps all other keys and comments, creates the file if missing), `replace`,
`create_if_missing`.

```yaml
steps:
  - action: allocate
    option: bedrock_port
  - action: install
    target: main
  - action: install
    target: bundle                 # all bundles whose `when` is true
  - action: first_start
    wait_for: plugins/Geyser-Spigot/config.yml
    timeout: 5m
  - action: config
    name: Port
    file: plugins/Geyser-Spigot/config.yml
    mode: merge
    values:
      bedrock.port: "{{ options.bedrock_port.port }}"
  - action: file
    from: messages.yml
    to: plugins/MyPlugin/messages.yml
    overwrite: false
  - action: command
    command: "lp creategroup vip"
  - action: restart
  - action: reload
    command: "myplugin reload"
  - action: wait
    log_contains: "[LuckPerms] Successfully enabled"
    timeout: 2m
  - action: verify
    file_exists: plugins/MyPlugin/data.db
  - action: script
    runtime: js
    code: |
      set("token", files.read("plugins/MyPlugin/token.txt").trim());

uninstall:
  - action: release
    option: bedrock_port
  - action: delete
    paths: [plugins/Geyser-Spigot]
    ask: true
```

## `variants`

```yaml
variants:
  - when: { field: server.software, is: velocity }
    replace:
      "plugins/Geyser-Spigot": "plugins/Geyser-Velocity"
```

Replaces strings in all paths before the steps run.

## `test`

Only used by the automated install test in this repo:

```yaml
test:
  options:                 # values for required options without default (never real secrets)
    bot_token: "test-token"
  software: paper          # currently only paper
  skip: "reason"           # skip the install test
```
