# localyhost Easy Install Templates

The install scripts behind **Easy Install** at localyhost: how a Minecraft plugin is set up with one click.

Our panel lists plugins live from **Modrinth** and **SpigotMC (via Spiget)**. Name, icon, description and
versions come from those APIs, not from this repo. For selected plugins, a template from this repo adds:

- ports (allocations) that are created or selected
- bundled dependencies (e.g. Floodgate for Geyser)
- config values that are set automatically
- a simple form for the customer (switches, sliders, selects …)

Anyone can read the templates, request new ones or submit their own as a pull request. Our team reviews every
template, and all templates are installed on a real server automatically every day.

## Pages

- **[Template Format](Template-Format)**: the complete specification with an example for every field type and action
- **[Panel Integration](Panel-Integration)**: how a panel loads templates, renders the form, runs steps and rolls back
- **[Script API](Script-API)**: the sandbox API for `script` steps
- **[Validation and Tests](Validation-and-Tests)**: all checks, the real install test and the CI workflows

## Flow

```
Store entry (Modrinth project ID / Spigot resource ID)
   │
   ▼
dist/index.json ── lookup + sha256 ──► templates/<id>/template.yaml
                                          │
                       requirements ok? ──┤
                                          ▼
                              form (groups + options)
                                          │  customer input
                                          ▼
                     steps: allocate → install → first_start → config → restart …
                                          │  error?
                                          ▼
                                 rollback (on_error)
```
