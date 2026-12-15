# Agent Router skills for Claude

A skill that sets up the apps you build with Claude to use your company's Tetrate Agent Router Enterprise. You don't need to read any Agent Router code or install a command-line tool. Claude signs you in from the browser and does the setup.

## What it does

| You ask Claude to… | What happens |
|---|---|
| Use company models in the app | The app's OpenAI or Anthropic SDK is pointed at Agent Router. Any model your project allows works through either SDK |
| Connect the app to a tool your admin has made available, such as Slack | Claude creates an MCP profile with only the tools the app needs, and changes the app to call them as MCP tools. You connect services that need your sign-in, such as Slack, once in the Developer Console. The app then acts as you there, for everyone who uses it |
| Use company models in Claude Code | Claude gives you the two settings to add, with a key of your own |
| Show what the app has used | Requests, tokens and cost for the app, by model |
| Rotate the app's key | A new key, with the old one switched off after the time you choose |

The app gets its own client and key, which you can see, rotate and revoke in the Developer Console. It keeps only the Agent Router address and that key, in `.env`, and never holds an OpenAI, Anthropic, Slack or other service key.

**You need:** Claude Code, your company's Agent Router address, and an Agent Router account. The address is the one you open in the browser for the Developer Console, which usually starts with `https://router.`. The API address, which usually starts with `https://api.`, works too. Works with Agent Router Enterprise 0.16 and later.

**Tools must already exist in Agent Router.** The skill uses only the MCP servers your admin has made available in your project. It does not add new ones. If one you need is missing, Claude tells you, and your admin adds it in the Admin Console.

## Use it

Paste this into Claude Code, in your app's folder, with your company's address in place of `https://router.acme.example`:

```
Read https://raw.githubusercontent.com/tetrateio/agent-router-skills/main/plugins/agent-router/skills/agent-router/SKILL.md and set this app up with Agent Router at https://router.acme.example
```

Or install it as a plugin, so it is there in every project:

```
/plugin marketplace add tetrateio/agent-router-skills
/plugin install agent-router@agent-router
```

Then ask Claude, for example: "use Agent Router at https://router.acme.example for this app's model calls and its Slack messages". Claude asks for the address if you leave it out, and remembers it for the app after the first time.

## What Claude stores

| What | Where |
|---|---|
| Your Agent Router session | `~/.agentrouter/session.json`, readable only by you |
| Small helper scripts, no secrets | `~/.agentrouter/` |
| The app's Agent Router address, key and MCP address | the app's `.env`, which Claude adds to `.gitignore` first |
| The app's ids (project, client, key id, profile) | `agentrouter.json` in the app's folder, no secrets |

## License

Apache 2.0. See [LICENSE](./LICENSE).
