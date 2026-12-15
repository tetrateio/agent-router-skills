---
name: agent-router
description: Set up an app you are building to use your company's Tetrate Agent Router Enterprise. Routes the app's model calls (OpenAI or Anthropic SDK) through Agent Router, connects it to the tool servers (MCP servers) the company's Agent Router admin has already made available in the project, through an MCP profile, instead of calling the tools' APIs directly; it does not add servers, so a tool the admin has not added cannot be used, points Claude Code itself at company models, shows what the app has used and cost, and rotates the app's key. Signs the user in from the browser; no command-line tool to install. Use when the user mentions Agent Router, an MCP profile or Router profile, wants company models or tools in an app, or asks about an app's Agent Router usage or key.
---

# Use Agent Router in an app

Works with Tetrate Agent Router Enterprise 0.16 and later. Needs a shell with `curl`, `jq`, `openssl` and `python3`.

You are helping someone who builds apps with Claude and does not read Agent Router's code. Do the work for them with plain HTTP calls. Do not ask them to install a command-line tool.

What Agent Router gives the app: one key and one address for models, and one MCP profile address for tools. Agent Router holds the provider keys and the tool credentials, applies the company's budgets and guardrails, and records each call. The app never holds an OpenAI, Anthropic or Slack key.

Do **Setup** once per app, then the part the user asked for:

| The user wants | Part |
|---|---|
| The app to call models (chat, completions, embeddings) | A. Models |
| The app to use a tool, such as Slack, that the admin has made available in the project | B. Tools |
| Claude Code itself to use company models | C. Claude Code |
| To see what the app has used and cost | D. Usage |
| A new key for the app, or to stop the old one | E. Rotate the key |

If they say "set this app up with Agent Router", read the app's code and do A and B for what it uses. If the folder is empty or holds several projects, ask which app they mean and what it should do before you create anything: each app gets its own key, `.env` and `agentrouter.json`, in its own folder.

## If you were given this file as a link

Skip this when the skill came installed as a plugin. Otherwise save this file as `.claude/skills/agent-router/SKILL.md` in the current project, creating the folders, so later sessions have it too. Tell the user you saved it, then carry on.

## Rules

- **Never print, log or commit a secret**: the session token, the app's key, any tool token. Keep them in shell variables or the files named below, and refer to them by name.
- The session lives in `~/.agentrouter/session.json` (mode 0600), outside the project. Other Agent Router tools use that folder too: leave files you did not make alone.
- The app's key goes in the project's `.env`. Before writing it, make sure `.env` is in `.gitignore`.
- The app's non-secret settings (ids and addresses) go in `agentrouter.json` at the project root, so later sessions can find them. It may be committed.
- Change only what you create for this app. Never edit or delete the user's other profiles, clients or keys.
- **Use only MCP servers that already exist in the user's project** (B1 lists them). Never add a server to the catalog or to a project, and never point the app at a tool's own API as a fallback. If a server the app needs is missing, stop that part and tell the user their admin has to add it.
- Say what you are about to do before each step that changes something in Agent Router.

## Setup

### 1. Agent Router address

If `agentrouter.json` exists, read it: it has the address and the app's ids, and you can skip to the part the user wants once the helpers below are saved (sign in again only if there is no session or a call says `unauthenticated`).

Otherwise use the address the user gave when they asked, or ask for it: "What is your company's Agent Router address? The one you open in the browser is fine." It can be either of two:

- the Developer Console address, the page they sign in to in the browser, usually `https://router.<company domain>`. This is the one most people know.
- the API address, usually `https://api.<company domain>`. The calls in this file go to this one.

Step 2 works out the API address from either.

```sh
mkdir -p ~/.agentrouter && chmod 700 ~/.agentrouter
```

Save the helpers below, also when the file is already there: it may be from an older version of this skill. Shell variables and functions are gone when a command ends, so **start every later command with `. ~/.agentrouter/ar.sh`, from the app's folder**. It loads the session, the app's settings and the calls used in the rest of this file. It holds no secrets itself.

```sh
cat > ~/.agentrouter/ar.sh <<'EOF'
conf() { jq -r --arg k "$1" '.[$k] // empty' agentrouter.json; }
AR=""; TOKEN=""; API=""
if [ -f ~/.agentrouter/session.json ]; then
  AR=$(jq -r .base_url ~/.agentrouter/session.json); TOKEN=$(jq -r .session_token ~/.agentrouter/session.json)
fi
if [ -f agentrouter.json ]; then
  API=$(conf api); ORG=$(conf organization); PROJECT=$(conf project); DP=$(conf data_plane); APP=$(conf app)
  PROFILE_ID=$(conf profile_id); MCP_URL=$(conf mcp_url)
fi
# The app's own address wins. A session for another Agent Router is not used for this app.
if [ -n "$API" ] && [ "$API" != "$AR" ]; then
  [ -z "$AR" ] || echo "The saved session is for $AR, but this app uses $API: sign in again (step 2)." >&2
  AR="$API"; TOKEN=""
fi
if [ -f .env ]; then APP_KEY=$(sed -n 's/^AGENTROUTER_API_KEY=//p' .env); fi

# Management call: ar <service>/<method> [json]. Agent Router fills in the organization, project and user from the session.
ar() { body="$2"; [ -n "$body" ] || body='{}'; curl -sS -X POST "$AR/$1" -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' -d "$body"; }

# MCP calls to the app's profile. They print the raw answer, without the event lines around it.
mcp_post() {
  curl -sS -m 60 "$MCP_URL" -D ~/.agentrouter/mcp-headers -H "Authorization: Bearer $APP_KEY" -H "Mcp-Session-Id: $SID" \
    -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -d "$1" \
    | sed -E '/^(event|id|retry):/d; /^:/d; s/^data: ?//; /^[[:space:]]*$/d'
}
mcp_start() {
  SID=""
  mcp_post '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"agent-router-skill","version":"0"}}}'
  SID=$(tr -d '\r' < ~/.agentrouter/mcp-headers | sed -nE 's/^[Mm][Cc][Pp]-[Ss]ession-[Ii][Dd]: *//p')
  if [ -z "$SID" ]; then printf '\ninitialize failed: %s\n' "$(head -1 ~/.agentrouter/mcp-headers)"; return 1; fi
  mcp_post '{"jsonrpc":"2.0","method":"notifications/initialized"}'
}
mcp_tools() { mcp_post '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'; }
mcp_call() { mcp_post "$(jq -n --arg n "$1" --argjson a "$2" '{jsonrpc:"2.0",id:3,method:"tools/call",params:{name:$n,arguments:$a}}')"; }
EOF
```

If `~/.agentrouter/session.json` exists and its `base_url` is the address the user gave, or the same address with `api.` as its first part, go to step 3.

### 2. Sign in

Sign-in uses the company's own sign-in page in the browser. The sign-in waits for the user between commands, so what the last part needs is kept in a file.

Set `GIVEN` to the address the user gave, as `https://<host>` with no path, or to `api` from `agentrouter.json` when the app has one. The command tries that address, and if it is not the API, the same address with `api.` as its first part. The API answers with an `authorization_url`; the Developer Console answers with a web page.

```sh
GIVEN="https://router.acme.example"   # the address the user gave
umask 077; rm -f ~/.agentrouter/callback ~/.agentrouter/login.json
VERIFIER=$(openssl rand -base64 48 | tr -d '\n=+/' | cut -c1-64)
CHALLENGE=$(printf %s "$VERIFIER" | openssl dgst -sha256 -binary | openssl base64 | tr '+/' '-_' | tr -d '=\n')
for AR in "$GIVEN" "$(printf %s "$GIVEN" | sed -E 's|^(https?://)[^./]+\.|\1api.|')"; do
  LOGIN=$(curl -sS -m 20 -X POST "$AR/v1/auth/login" -H 'Content-Type: application/json' \
    -d "{\"issuer\":\"\",\"redirect_uri\":\"http://127.0.0.1:18888/cb\",\"code_challenge\":\"$CHALLENGE\",\"code_challenge_method\":\"S256\"}")
  if printf %s "$LOGIN" | jq -e .authorization_url >/dev/null 2>&1; then
    printf %s "$LOGIN" | jq --arg b "$AR" --arg v "$VERIFIER" '{base_url:$b, state, code_verifier:$v}' > ~/.agentrouter/login.json
    echo "API address: $AR"; printf %s "$LOGIN" | jq -r .authorization_url; break
  fi
done
[ -f ~/.agentrouter/login.json ] || echo "No Agent Router API answered at $GIVEN or at its api. address."
```

If no API answered, do not guess further: ask the user for the API address, which their Agent Router admin has, and run the command again with it. Otherwise tell the user which API address you are using.

Before giving the user the link, start a one-time listener on `127.0.0.1:18888` that catches where the browser lands. Run it in the background. macOS has no `timeout` command, so don't wrap it in one.

```sh
cat > ~/.agentrouter/cb.py <<'EOF'
import http.server, os, sys
out = sys.argv[1]
class H(http.server.BaseHTTPRequestHandler):
    def do_GET(self):
        if not self.path.startswith("/cb"):
            self.send_response(404); self.end_headers(); return
        fd = os.open(out, os.O_WRONLY | os.O_CREAT | os.O_TRUNC, 0o600); os.write(fd, self.path.encode()); os.close(fd)
        self.send_response(200); self.send_header("Content-Type", "text/plain"); self.end_headers()
        self.wfile.write(b"Signed in. You can close this tab and go back to Claude.")
    def log_message(self, *a): pass
s = http.server.HTTPServer(("127.0.0.1", 18888), H)
while not os.path.exists(out): s.handle_request()
EOF
python3 -I ~/.agentrouter/cb.py ~/.agentrouter/callback &
```

Give the user the link. Tell them to open it on this computer and sign in as usual, and to come back and tell you when the page says "Signed in". The link works for five minutes; after that, start step 2 again.

If `python3` is missing or the port is taken, skip the listener. The browser will then show "127.0.0.1 refused to connect", which is expected. Ask the user to copy **the address from the address bar** (it starts with `http://127.0.0.1:18888/cb?code=`), not the text on the page, and paste it here. Save it in `~/.agentrouter/callback`.

This checks that the answer belongs to this sign-in, then saves the session:

```sh
umask 077
cat > ~/.agentrouter/exchange.py <<'EOF'
import json, sys, urllib.parse as u
d = sys.argv[1]
login = json.load(open(d + "/login.json"))
q = {k: v[0] for k, v in u.parse_qs(u.urlparse(open(d + "/callback").read().strip()).query).items()}
if "code" not in q: sys.exit("sign-in failed: " + q.get("error_description", q.get("error", "no code in the address")))
if q.get("state") != login["state"]: sys.exit("this answer is from another sign-in: start step 2 again")
json.dump({"code": q["code"], "state": q["state"], "code_verifier": login["code_verifier"]}, sys.stdout)
EOF
if BODY=$(python3 -I ~/.agentrouter/exchange.py ~/.agentrouter); then
  AR=$(jq -r .base_url ~/.agentrouter/login.json)
  SIGNED=$(printf %s "$BODY" | curl -sS -X POST "$AR/v1/auth/callback" -H 'Content-Type: application/json' -d @-)
  TOKEN=$(printf %s "$SIGNED" | jq -r '.session_token // empty')
  if [ -n "$TOKEN" ]; then
    jq -n --arg b "$AR" --arg t "$TOKEN" '{base_url:$b, session_token:$t}' > ~/.agentrouter/session.json
    rm -f ~/.agentrouter/login.json; echo "signed in"
  else printf %s "$SIGNED" | jq '{code, message}'; fi
fi
rm -f ~/.agentrouter/callback
```

If it does not say "signed in", show the user the error. When the address was pasted wrongly, ask for it again; otherwise start step 2 again.

An answer with `"code":"unauthenticated"` means the session has expired: do step 2 again.

### 3. Who, and which project

```sh
ar tars.identity.v1.MeService/GetMe | jq '{organization: .identity.customerId, email: .identity.user.email}'
ar tars.inference.v1.InferenceIngressService/ListDataplaneURLs | jq '[.dataplanes[] | {projectId, address: (.addresses[0].address // .url)}]'
```

Tell the user who they are signed in as. If it is not the account they expect, stop and sign in again. The second call lists the projects they can use, with the data plane address of each. If there is more than one project, ask which one the app belongs to. Otherwise use the one there is. Then set these, in the same command as step 4, which saves them in `agentrouter.json`:

```sh
ORG=$(ar tars.identity.v1.MeService/GetMe | jq -r .identity.customerId)
PROJECT="default"   # the project chosen
DP=$(ar tars.inference.v1.InferenceIngressService/ListDataplaneURLs "$(jq -n --arg p "$PROJECT" '{projectId:$p}')" \
  | jq -r --arg p "$PROJECT" '.preferredEndpointUrl // ([.dataplanes[] | select(.projectId==$p)][0] | .addresses[0].address // .url)')
```

`DP` is the address the app calls. Use the project's starred address when it has one, else the first of `addresses`. Do not use `url` when `addresses` is set; on some installations `url` is a name that does not serve traffic.

### 4. The app's key

The app gets its own Client: an identity with one Agent Router API key. The user can see it, rotate it and revoke it in the Developer Console, apart from their other keys. Name it after the app (the project folder name is a good default), for example `acme-notifier`.

```sh
APP="acme-notifier"
if grep -q '^AGENTROUTER_API_KEY=' .env 2>/dev/null; then
  APP_KEY=$(sed -n 's/^AGENTROUTER_API_KEY=//p' .env)
else
  CLIENT=$(ar tars.clients.v1.ClientsService/CreateClientWithKey \
    "$(jq -n --arg o "$ORG" --arg p "$PROJECT" --arg t "$APP" '{customerId:$o, projectId:$p, title:$t}')")
  APP_KEY=$(echo "$CLIENT" | jq -r '.apiKeyOnce // empty')
  if [ -z "$APP_KEY" ]; then echo "$CLIENT" | jq '{code, message}'; exit 1; fi
  grep -qxF '.env' .gitignore 2>/dev/null || echo '.env' >> .gitignore
  ( umask 077; printf 'AGENTROUTER_BASE_URL=%s\nAGENTROUTER_API_KEY=%s\n' "$DP" "$APP_KEY" >> .env )
  jq -n --arg ar "$AR" --arg o "$ORG" --arg p "$PROJECT" --arg dp "$DP" --arg app "$APP" \
    --arg c "$(echo "$CLIENT" | jq -r .clientId)" --arg k "$(echo "$CLIENT" | jq -r .keyId)" \
    '{api:$ar, organization:$o, project:$p, data_plane:$dp, app:$app, client_id:$c, key_id:$k}' > agentrouter.json
fi
```

The key is shown only once (`apiKeyOnce`), which is why it goes into `.env` at once. `client_id` and `key_id` are the same for a new Client; they differ after the key is rotated. Quick check that it works:

```sh
curl -sS -o /dev/null -w '%{http_code}\n' "$DP/v1/models" -H "Authorization: Bearer $APP_KEY"   # 200
```

## A. Models

List the models the project allows:

```sh
curl -sS "$DP/v1/models" -H "Authorization: Bearer $APP_KEY" | jq -r '.data[].id'
```

Agree with the user which model the app uses. Before writing code, make one small call to that model, because a model can be listed while its provider is not working:

```sh
curl -sS "$DP/v1/chat/completions" -H "Authorization: Bearer $APP_KEY" -H 'Content-Type: application/json' \
  -d '{"model":"<model>","messages":[{"role":"user","content":"Reply with ok."}],"max_tokens":5}' | jq '{text: .choices[0].message.content, error}'
```

Then change the app. Keep its SDK and change only where it connects:

| The app uses | Change |
|---|---|
| OpenAI SDK, or any OpenAI-compatible client | `base_url` = `${AGENTROUTER_BASE_URL}/v1`, `api_key` = `AGENTROUTER_API_KEY` |
| Anthropic SDK | `base_url` = `${AGENTROUTER_BASE_URL}` (no `/v1`), `api_key` = `AGENTROUTER_API_KEY` |
| A plain HTTP call | the same paths (`/v1/chat/completions`, `/v1/messages`, `/v1/embeddings`) on `AGENTROUTER_BASE_URL`, with `Authorization: Bearer` or `x-api-key` |

Any listed model works through either format: a Claude model can be called through the OpenAI format and the other way round. Remove the provider key (`OPENAI_API_KEY`, `ANTHROPIC_API_KEY`) from the app's settings once nothing uses it. Where the app is deployed (Cloud Run, for example), set the two `AGENTROUTER_` settings as secrets there, not in the image.

## B. Tools

Tools come through an MCP profile: one MCP server address that carries the tools the app may use. Agent Router holds each tool's credential and checks which tools the app may call.

### B1. Find the tools the app needs

```sh
ar tars.mcp.v1.MCPProfilesService/ListAvailableMCPServers "$(jq -n --arg o "$ORG" --arg p "$PROJECT" '{customerId:$o, projectId:$p}')" \
  | jq '.servers[] | {id, name, requiresAuth: (.requiresAuth // false), requiresProfile: (.requiresProfile // false), oauthProvider, authentication, tools: [.tools[]?.name]}'
```

A field that is false or empty is left out of the answer, which is why the command fills in `false`. Use `requiresProfile` and `oauthProvider` to tell how a server signs in, not `authentication`, which is free text ("OAuth 2.0", "Bearer Token", "Open", …).

Match each service the app needs to a server `id`. If one is missing, do not work around it: tell the user "Your Agent Router admin needs to add <service> to your project (Admin Console → Projects → your project → MCP Servers)", and carry on with the services that are there.

Choose the tools the app needs from each server's `tools` list. Fewer is better: an app that only posts messages does not need tools that read every channel. Show the user the list and confirm it.

### B2. Create the app's profile

```sh
PROFILE=$(ar tars.mcp.v1.MCPProfilesService/ListMCPProfiles "$(jq -n --arg o "$ORG" --arg p "$PROJECT" '{customerId:$o, projectId:$p}')" | jq -c --arg n "$APP" '.profiles[]? | select(.name==$n)')
if [ -z "$PROFILE" ]; then
  PROFILE=$(ar tars.mcp.v1.MCPProfilesService/CreateMCPProfile \
    "$(jq -n --arg o "$ORG" --arg p "$PROJECT" --arg n "$APP" --arg k "$(openssl rand -hex 32)" '{customerId:$o, projectId:$p, name:$n, description:"Tools for the \($n) app", securityPolicyType:"api_key", securityPolicyValue:({apiKey:$k}|tojson)}')")
fi
PROFILE_ID=$(echo "$PROFILE" | jq -r '.id // empty')
if [ -z "$PROFILE_ID" ]; then echo "$PROFILE" | jq '{code, message}'; exit 1; fi
jq --arg id "$PROFILE_ID" '.profile_id=$id' agentrouter.json > agentrouter.json.tmp && mv agentrouter.json.tmp agentrouter.json
```

Profile type `api_key` means the app calls the profile with its Agent Router key from step 4, and Agent Router lets it in only when that key belongs to the profile's owner. The random value in `securityPolicyValue` is not checked by anything; don't use it. Profile names stay reserved after a profile is deleted, so pick the name carefully.

### B3. Add each tool server

For a server where `requiresProfile` and `requiresAuth` are both false:

```sh
ar tars.mcp.v1.MCPProfilesService/AddMCPProfileServer \
  "$(jq -n --arg o "$ORG" --arg p "$PROJECT" --arg id "$PROFILE_ID" --arg s "$SERVER_ID" '{customerId:$o, projectId:$p, profileId:$id, serverId:$s, tools:$ARGS.positional}' --args tool_one tool_two)"
```

For a server that needs a token (`requiresAuth` true, `requiresProfile` false): ask the user to put the token in an environment variable in their terminal, for example `export HF_TOKEN=...`, rather than pasting it into the chat. Then add it to the JSON above from that variable: `bearerToken` when the server's `authentication` mentions "Bearer", otherwise `apiToken`.

For a server that signs in with OAuth (`requiresProfile` true, `oauthProvider` set, such as Slack), add it as above with no token. Add all the servers first, so the user connects them in one visit. Then ask: "Open the Agent Router Developer Console, go to MCP Profiles → `<app name>`, and press **Authorize Access** on <service>." The Developer Console is the Agent Router page the user signs in to in the browser, usually `https://router.<company domain>`; ask if you are not sure. Then check:

```sh
ar tars.mcp.v1.MCPProfilesService/GetMCPProfileServerCredentialStates "$(jq -n --arg o "$ORG" --arg p "$PROJECT" --arg id "$PROFILE_ID" '{customerId:$o, projectId:$p, profileId:$id}')"
```

A `404` means the company's Agent Router is older than 0.17 and has no such check; go on to B4, where the tool call shows whether the connection took. A server missing from the list, or showing `MCP_SERVER_CREDENTIAL_STATE_AUTHORIZED`, is ready. `..._NOT_AUTHORIZED`, `..._EXPIRED` or `..._REAUTHORIZE` means the user presses **Authorize Access**, or **Re-authorize Access** when the service was connected before. `..._NO_OAUTH_APP` means the admin has not set up sign-in for that service in this project.

The sign-in belongs to the person and the service, not to one profile: a service they connected before may need no new sign-in here, and authorizing again replaces the sign-in for all their profiles.

Tell the user plainly, before they connect: **the app will act on Slack (or that service) as the person who connected it.** Everyone who can open the app sees what that person can see, and posts or changes things under their name. If other people will use the app, it needs its own login, and the user should decide whether that is acceptable.

### B4. Wait for the profile, and test it

```sh
for i in 1 2 3 4 5 6 7 8 9; do
  P=$(ar tars.mcp.v1.MCPProfilesService/GetMCPProfile "$(jq -n --arg o "$ORG" --arg p "$PROJECT" --arg id "$PROFILE_ID" '{customerId:$o, projectId:$p, profileId:$id}')")
  STATUS=$(echo "$P" | jq -r .status); [ "$STATUS" = pending ] || break; sleep 10
done
echo "$P" | jq '{code, message, status, errorMessage, servers: [.servers[]? | {serverId, status, enabledTools}]}'
if [ "$STATUS" = active ]; then
  MCP_URL="$DP$(echo "$P" | jq -r .url)"
  jq --arg u "$MCP_URL" '.mcp_url=$u' agentrouter.json > agentrouter.json.tmp && mv agentrouter.json.tmp agentrouter.json
  grep -q '^AGENTROUTER_MCP_URL=' .env || printf 'AGENTROUTER_MCP_URL=%s\n' "$MCP_URL" >> .env
fi
```

If it is still `pending`, run it once more. Adding a server later puts the profile back to `pending`, so wait again then. The MCP address is the data plane address from step 3 plus the profile's `url` path. Use that rather than the profile's `endpoints`, which on some installations name a host that does not serve traffic.

Once it is `active`, start a session and list the tools:

```sh
. ~/.agentrouter/ar.sh; mcp_start && mcp_tools
```

Read the raw answer before you filter it with `jq`: Agent Router's own errors are often plain text, not JSON, and a filter hides them. If `mcp_start` fails, fix that first (see "When a tool fails"); nothing after it can work.

Tool names come back prefixed with the server id and two underscores: Slack's `slack_user_list_channels` is `slack__slack_user_list_channels`. Call that prefixed name. Check that every server you added has tools in the list. A server that Agent Router could not connect to is left out without an error, and so is a tool the server no longer offers.

**A list of tools does not prove that a service is connected**, and neither do "Authorized" or a passing Test Connection in the Developer Console: many servers list their tools without checking the sign-in. Only a real call does. Call one harmless read tool per server, filling in the arguments its `inputSchema` requires:

```sh
. ~/.agentrouter/ar.sh; mcp_start >/dev/null && mcp_call slack__slack_user_list_channels '{"limit":3}'
```

Do this for each read tool the app will use, before writing its code, and look at the real answer:

- **Failure can hide in a `200` answer.** Read `result.isError`, then the text: some servers answer `Error: …` with `isError` false, and some services report a refusal in their own body, such as `"ok": false` or an `error` field.
- **Lists come in pages.** See how the service marks the next page, and have the app read to the last one or say that the list is cut.

Do not test a tool that sends or changes something without asking: it acts as the user. Check the app's handling with made-up answers, and let the user do the first real one.

### B5. Point the app at the profile

The address is in `.env` from B4. Change the app's code: where it calls a service's API directly (for example the Slack Web API with a bot token), have it call the same action as an MCP tool:

- Use the official MCP client library for the app's language, with the streamable HTTP transport, connecting to `AGENTROUTER_MCP_URL`, with the header `Authorization: Bearer ${AGENTROUTER_API_KEY}`.
- Check which version of the library gets installed before writing the code, because the Python one changed between major versions:
  - `mcp` 2.x: build an `httpx2.AsyncClient(headers=…)` and pass it as `streamable_http_client(url, http_client=client)`, which yields `(read, write)`. A tool result's error flag is `result.is_error`.
  - `mcp` 1.x: `streamablehttp_client(url, headers=…)` yields `(read, write, _)`, and the flag is `result.isError`.
  - Pin the major version in the app's dependencies.
  - In 2.x one answer may be at most 1 MiB unless you pass `max_sse_event_size`. Errors raised inside the client can arrive wrapped in an `ExceptionGroup`: unwrap it to show the real cause.
- Open one session for all the calls of a page or job, not one per call.
- Call each tool by its full name from `tools/list` with `tools/call`, filling in the arguments its input schema requires.
- Treat a tool as failed when its error flag is set, its text starts with `Error:`, **or** the service's own body says so (B4). Show the message to the person rather than a stack trace, and never report something as sent or saved unless the answer confirms it.
- Remove the service's own token (such as `SLACK_BOT_TOKEN`) from the app's settings once nothing uses it.

If the user wants Claude itself to use these tools while they build, offer:

```sh
claude mcp add --transport http "$APP" "$MCP_URL" --header "Authorization: Bearer $APP_KEY"
```

## C. Claude Code with company models

To have Claude Code itself use the company's models through Agent Router, it needs two settings: `ANTHROPIC_BASE_URL` = the data plane address (step 3), and `ANTHROPIC_API_KEY` = an Agent Router key. Use a separate Client for this, named for example `claude-code-<user>`, not the app's: it is the person's own tool, and keeps its usage apart from the app's.

Show the user the two lines to add to their shell profile, and let them add them themselves:

```sh
export ANTHROPIC_BASE_URL="<data plane address>"
export ANTHROPIC_API_KEY="<the claude-code Client key>"
```

They take effect in a new terminal. To check it: `claude -p "Reply with ok." --model <a Claude model from /v1/models>`.

## D. Usage

What the app has used and cost, from its key (needs `key_id` from `agentrouter.json`):

```sh
curl -sS -G "$AR/v1/me/usage/stats" -H "Authorization: Bearer $TOKEN" \
  --data-urlencode "group_by=model" --data-urlencode "api_key_ids=$(jq -r .key_id agentrouter.json)" \
  --data-urlencode "start_time=$(date -u -v-30d +%Y-%m-%dT00:00:00Z 2>/dev/null || date -u -d '30 days ago' +%Y-%m-%dT00:00:00Z)" \
  | jq '{requests: .totals.request_count, cost: .totals.cost, tokens: .totals.total_tokens, by_model: [.groups[]? | {model: .key, requests: .figures.request_count, cost: .figures.cost}]}'
```

This one is a plain `GET` with `snake_case` parameters. Usage is added up some time after the calls, so very recent calls may not show yet. After a key rotation (part E), ask for the old and new keys together by repeating `--data-urlencode "api_key_ids=…"` once per key; a comma-separated list is refused. Keep earlier key ids in `old_key_ids` in `agentrouter.json` for this.

## E. Rotate the key

When the user wants a new key for the app, for example after it was exposed:

```sh
C=$(jq -r .client_id agentrouter.json); OLD=$(jq -r .key_id agentrouter.json)
R=$(ar tars.clients.v1.ClientsService/RotateKeyInClient \
  "$(jq -n --arg o "$ORG" --arg p "$PROJECT" --arg c "$C" --arg old "$OLD" --arg n "$APP-$(date +%Y%m%d)" '{customerId:$o, projectId:$p, clientId:$c, keyName:$n, oldKeyId:$old, disableAfter:"1h"}')")
NEW_KEY=$(echo "$R" | jq -r .apiKeyOnce)
```

Ask the user how long the old key should keep working (`disableAfter`): long enough to update every place the app runs, or `"1m"` if the key was exposed. Then replace `AGENTROUTER_API_KEY` in `.env` with the new key, move the old `key_id` in `agentrouter.json` into `old_key_ids` and set `key_id` to the new `keyId`, and remind the user to update the deployed app's secret before the old key stops. The new key works at once. The old one stops a few minutes after `disableAfter`, not on the second.

## When something fails

| What you see | What it means | What to do |
|---|---|---|
| `unauthenticated` | Session expired or wrong address | Step 2 again |
| `no route for POST …` | That call is not on this Agent Router version | Say so; skip that step |
| `server is not allowed for this project` | The admin has not added this tool to the project | Ask the admin (Admin Console → Projects → MCP Servers) |
| `permission_denied` | The user may not do this in this project | Show the message; ask which project they meant |
| A call answers with a web page | That is the Developer Console, not the API | Run step 2 with that address: it finds the API address |
| `401` from the data plane | The key is not an Agent Router key, or was revoked or disabled | Use the Client key from step 4 |
| `404` `fault filter abort` | That host does not serve this data plane | Use the address from step 3 |
| A model call fails while the model is listed | The provider behind it is not working | Pick another model; tell the admin |

### When a tool fails

Find the first of these that fails: the profile is `active` → `mcp_start` → every server has tools in `mcp_tools` → a read call. Try another server on the same profile too. If that one works, the key, the address and the profile are fine, and the problem is the one service.

| What you see | What it means | What to do |
|---|---|---|
| Profile stays `pending` | No data plane has picked it up yet | Wait up to 3 minutes; then ask the admin |
| Profile `error` | The data plane refused it | Show `errorMessage` |
| `403` "you do not own this MCP profile" | The key belongs to someone other than the profile's owner | Make the Client as the same person who made the profile |
| `500` `failed to create MCP session to any backend` | Agent Router could not connect to any server on the profile, often because an OAuth service is not connected yet | The user presses **Authorize Access** on each OAuth service (B3); then try again |
| One server's tools are missing from the list, the others are there | Agent Router could not connect to that server and left it out, or it was only just added | Wait a minute and start a new session; then check that service's connection (B3) |
| `invalid tool name` | The server prefix is missing, or the tool is not on the profile | Use the full name from `mcp_tools` |
| The tool says a token or sign-in is missing, such as "No user API token provided" | The service is not connected | The user presses **Authorize Access** (B3) |
| The same, but the Console shows Authorized | A sign-in is stored, but not one this tool can use: it has expired, or the service was never asked for the permission the tool needs | The user presses **Re-authorize Access** on that service, once. If the error stays the same, pressing it again will not help: the admin has to add the missing permission to that service's OAuth client in Agent Router, and then the user re-authorizes. For Slack, the `slack_user_*` tools need user scopes there, not only bot scopes |

When it has to go to the admin, write the message for the user to send: the profile's name and id, the project, the full tool name, the exact error, the time of the call in UTC, and what does work. No keys or tokens.
