Templates allow you to customize the report's look and feel. Currently the following template is available:
- `full.html`: Enables all features (outline navigation, syntax highlighting, charts). Requires internet access for CDN resources.

Each module has its own template, specified in `config.json` under `<module>.template`:
- `healthcheck`: `healthcheck/full.html`
- `log`: `log/full.html`
- `gmd`: `gmd/full.html`
- `ftdc`: `ftdc/full.html`

When you create your own template, place `{{ content }}` where the rendered report should appear. The placeholder is replaced with the generated HTML at runtime.
