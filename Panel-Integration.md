# Panel Integration

How the localyhost panel uses this repo (and how any other panel could). The reference implementation of the flow is `tools/lib/runner.mjs` (used by the install
test), and `tools/lib/conditions.mjs` shows how conditions and placeholders are evaluated.

## 1. Load the index

Pin a **tag or commit**, never `main`:

```
https://raw.githubusercontent.com/<org>/<repo>/<tag>/dist/index.json
```

```json
{
  "schema": 1,
  "templates": [
    { "id": "luckperms", "path": "templates/luckperms/template.yaml", "sha256": "…",
      "tested_with": "v5.5.71-bukkit", "software": ["paper", "purpur", "spigot", "folia"], "mc": null, "files": [] }
  ],
  "modrinth": { "Vebnzrzj": "luckperms" },
  "spigot":   { "28140": "luckperms" }
}
```

Only enabled templates are listed. If `schema` is not `1`, ignore the index.

## 2. Find the template

For a store entry, look up `index.modrinth[projectId]` or `index.spigot[resourceId]`. No hit → no Easy Install button.
Load `path` (and every file in `files`) from the same tag and **compare the SHA-256** of the template file with
`sha256`. If it does not match, don't use it.

## 3. Check requirements

- `requirements.software` contains the server's software
- `requirements.mc` matches the server's MC version (space-separated ranges, e.g. `>=1.20.5 <1.22`)
- `requirements.java` matches the Java version of the server image

If a check fails, show the button disabled with the reason.

## 4. Render the form

- Show `groups` in order; options without `group` go into a general section before the groups.
- Show `options` in file order inside their group.
- `advanced: true` (group or option) → only in expert mode.
- `show_when` false → hide the field. `enable_when` false → grey it out and show `disabled_hint`.
- Re-evaluate conditions on every change. Conditions can use other options, `server.*` and `bundle.*`.
- Hidden or greyed-out fields are **not saved and not validated**; steps use their `default`.
- Validate visible fields: `required`, `min`/`max`, `min_length`/`max_length`, `pattern`, choices.
- `info` fields are just hint boxes (`style: info | warning`).
- `preview: mc-color` → show a live preview of `&`/`§` color codes.
- `secret` with `generate: true` → offer a "generate random" button.

### Allocations

- `select`: dropdown with the customer's free allocations (`exclude_primary` hides the main port, `unique` hides ports
  used by other installed templates).
- `create`: nothing to select; the panel creates one in the `allocate` step (prefer `prefer_port`, protocol `protocol`,
  name `label_on_create`).
- `select_or_create`: dropdown plus "create new port".

The value passed to steps is `{ id, ip, alias, port, protocol, created }`. `created: true` only if the panel created it.

## 5. Install request

Example request from the frontend to the backend:

```json
POST /api/servers/7f3a2c/plugins/easy-install
{
  "template": "geyser",
  "index_ref": "v1.0.0",
  "source": { "type": "modrinth", "project_id": "wKkoqHrH", "version_id": "auto" },
  "options": {
    "bedrock_port": { "mode": "create" },
    "motd_passthrough": false,
    "motd": "&aWelcome &7to my server",
    "floodgate_enabled": true,
    "floodgate_prefix": "."
  }
}
```

The backend validates the options again (never trust the frontend), drops hidden/greyed-out fields, fills in defaults,
resolves allocations and stores the final values with the installation (needed for uninstall).

## 6. Run the steps

1. Evaluate `bundle[].when` → set of installed bundles (`bundle.<id>`).
2. Evaluate `variants` and replace paths.
3. Run `steps` in order; skip a step if its `when` is false.
4. Render placeholders in all string values right before a step runs (`{{ script.* }}` can change during the run).
5. `install`: choose the newest plugin version that matches the server software and MC version.
6. Write config files with `mode: merge` without destroying comments where possible.

### Errors and rollback

`on_error` decides what happens when a step fails:

- `rollback` (default): undo everything done so far in reverse order: delete installed jars, restore changed config
  files from a backup taken before the first change, release allocations with `created: true`, delete copied files.
  Then start the server in its previous state.
- `stop`: stop at the failed step and keep everything as it is (for debugging).
- `continue`: log the error and run the next step.

Show the customer which step failed (`name` or action) and keep the log for support.

## 7. Uninstall

1. Stop the server.
2. Run `uninstall` with the stored option values.
3. `delete` with `ask: true` → ask the customer first ("Delete plugin data too?"). If they say no, skip the step.
4. `release` → only release the allocation if `created: true`; selected allocations stay with the customer.
5. Remove the plugin jars the panel installed (it knows them from the install).

## Security notes

- Never allow paths outside the server folder (check again on the backend; the validator rejects them as well).
- `script` steps must run in a real sandbox without network, shell or file access outside the server container.
