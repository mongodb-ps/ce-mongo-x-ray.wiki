## Output Template
Different template allows you to customize the report in your own way. Currently there are the following templates:
- `standard.html`: Standard output.
- `no-netork.html`: Removed the link to the resources on the internet. Embeds the content directly into the template instead.
- `full.html`: Enable all features. Need internet access.

When you create your own template, put the `{{ content }}` in a proper position. The placeholder will later be replaced by the report content.