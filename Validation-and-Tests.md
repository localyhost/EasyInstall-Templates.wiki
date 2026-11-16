# Validation and Tests

```bash
npm ci
npm test                 # unit tests + broken fixtures
npm run validate         # schema + logic checks for all templates
npm run build            # dist/index.json (deterministic)
npm run test-install     # real install on a Paper server (needs Java 25)
npm run check-ids        # check Modrinth/Spigot IDs against the APIs
```

## `npm run validate`

First the JSON Schema (strict: unknown fields are errors everywhere), with readable messages such as
`steps[3] (config).foo: field is not allowed here`. Then logic checks:

1. folder name is a valid ID (except `_` folders); the file starts with the schema comment
2. option keys are unique, `group` exists
3. `min ≤ max`, `default` within range
4. `default` of select/radio/multiselect is one of the `options`
5. `pattern` is a valid regex (and matches the default)
6. every condition refers to an existing field (no `info`), a valid `server.*` or an existing `bundle.*`
7. no cycles in `show_when`/`enable_when` (the message shows the cycle, e.g. `a → b → a`)
8. every `{{ options.x }}` exists; `{{ options.x.y }}` only for allocations with `y` in `id, ip, alias, port, protocol, created`; no logic in placeholders
9. `allocate`/`release` refer to an `allocation` option
10. every allocation is allocated in `steps` and released in `uninstall`
11. `install.target` is `main`, `bundle` or an existing bundle ID
12. no absolute paths, no `..`; `file.from` exists in `templates/<id>/files/`
13. ⚠ deleting plugin data in `uninstall` without `ask: true`
14. Modrinth and Spigot IDs are unique across all templates
15. ⚠ `meta.updated` older than 180 days

Errors → exit code 1. Warnings (⚠) → exit code 0.

## `npm run test-install`

Installs templates on a **real Paper server**:

1. picks the newest stable Paper version that matches `requirements.mc` and has a plugin build
2. downloads Paper (PaperMC API) and the plugin (Modrinth or Spiget)
3. runs all `steps` like a panel would (allocations are simulated, `test.options` provides values for required fields)
4. starts the server and fails on plugin errors in the log
5. checks that every config value is still set after the restart (catches wrong key paths)
6. runs `uninstall` and starts the server again

```bash
npm run test-install                       # all enabled templates
npm run test-install -- luckperms geyser   # only these
npm run test-install -- geyser --force     # also disabled ones
```

Logs end up in `test-results/<id>.log`.

## CI (GitHub Actions)

| Workflow | When | What |
|---|---|---|
| `validate.yml` | push to `main`, every PR | `npm test`, `npm run validate`, `dist/index.json` up to date |
| `install-test-pr.yml` | PRs that change templates/tools/schema | install test for the changed templates (all if tools/schema changed) |
| `install-test-daily.yml` | daily 03:17 UTC + manually | install test for all enabled templates; opens **"Install script &lt;id&gt; is broken"** (label `install-test`), comments if still broken, closes when fixed |
| `check-ids.yml` | weekly | `npm run check-ids` |
