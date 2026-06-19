The log analysis is capable to use AI for warning/error/fatal log analysis. The logs are grouped before analyzing. Meaning the same type of log (recognized by `id` in the log) will be only analyzed once.

To enable AI, you need to set the `ai_support` in `config.json` to one of the following:
- `gpt`: Open AI.
- `none`: (Default) Disable AI.

You also need to finish the following set ups before you can use this feature.

## Use OpenAI API
Using OpenAI API requires you to have OpenAI API subscription. You need to export API key before running the tool, and whenever there are W/E/F logs, they will be sent to OpenAI for analysis.
```bash
export OPENAI_API_KEY=<your api key>
```
It's also possible to customize which GPT model to use, but for now it's defined as a const `GPT_MODEL` in `x_ray.ai`.