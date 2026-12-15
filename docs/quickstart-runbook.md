# Quickstart Runbook — test script for `quickstart.html`

> **Status:** Fresh-machine test companion to `quickstart.html`. This is **not** site content
> (`docs/` is excluded from the Jekyll build). The page is the source of truth for copy; this
> runbook mirrors its arc for running the flow end-to-end and capturing real values.
>
> **Who runs it:** a **person**, ideally a stranger on a clean laptop with a fresh Workato trial. They do
> the "you" steps; their coding agent does the "agent" steps, from the same prompts the page gives. The
> agent never reads this file.
>
> **Acceptance test (Principle 3):** run this start-to-finish on a clean laptop, ideally with a
> stranger. If the first five minutes feel rough, that's a bug — fix the page/runbook, not the tester.
>
> **This version covers Path 1 (AIRO MCP, agent-driven)**, verified end to end on a fresh trial in
> Nov–Dec 2026 with `wk` 1.1.0. The previous skills-driven arc (recipe-skills, `wk init`, `wk lint`,
> visualizer, `wk push`) is in git history and is planned as a separate "learn the CLI" Path 2.

---

## The story we're telling

**One sentence of intent → a deployed, proven `onboard_new_hire` API endpoint.**

The Workato difference we land at least once: anyone can wrap *one* API as a tool. Composing a
**governed, multi-system** orchestration — Salesforce + Slack — into a single agent-callable tool
is what only Workato's platform underneath makes possible.

**Who builds what:** **AIRO** (Workato's AI automation engineer, reached as an MCP server) builds the
recipe directly in the workspace. The agent uses the **`wk` CLI** for what AIRO can't do: create the
project, start the recipe, expose it as an endpoint, mint a key, and call it.

**Portability framing (Principle 2 / 1.8):** every command can be shown in one agent (e.g. Claude
Code), but the copy says **"your agent"** — Claude, Cursor, Windsurf, Codex, or any agent. The one
agent-specific step is adding AIRO as an MCP server (step 3); the page shows Claude Code and points
other agents to Workato's per-client setup guides.

**Where the human is needed:** creating the API client in the Workato UI, signing in to the Salesforce
and Slack connections (OAuth, in a browser), and the Salesforce/Slack test-account setup. Everything
else runs from the terminal. The self-test is a real HTTP call against the live, governed endpoint
(no mockups), made by the agent.

### The scenario (decisions locked)
Given a new hire's email, the automation:
1. Looks up their **Salesforce `User` record**, including **Title** and **Department**.
2. Adds them to the **`#team-welcome`** Slack channel.
3. Posts a **personalized welcome message** introducing them to the team (name, title, department).

Exposed through an **API-endpoint trigger** named **`onboard_new_hire`**, which **your agent calls
over HTTP and verifies** — the moment nobody else can show.

**Two people, two emails.** The tester (who owns the Salesforce org, the Slack workspace, and the
Workato connections) and a **demo new hire** with a different email. Using the tester's own email as
the new hire fails: Slack returns `cant_invite_self` and the endpoint answers HTTP 500.

---

## The arc (matches the page order)

| # | Step | Surface | Who acts |
|---|------|---------|----------|
| 0 | Prerequisites (two emails, Slack, Salesforce) + install `wk` | brew / scoop | you |
| 1 | Create an API client & token | Workato UI: Workspace admin → API clients | you |
| 2 | Authenticate `wk` | `wk auth login --region trial` | you |
| 3 | Connect your agent to AIRO | `claude mcp add …/airo_mcp` (or your agent's MCP config) | you |
| 4 | Have your agent create a project | `wk folders create` | you → agent |
| 5 | Create your connections | Workato UI: project → Create → Connection | you |
| 6 | Prompt your agent; AIRO builds the recipe | your agent → AIRO MCP tools | you → agent |
| 7 | Your agent starts, exposes & tests the recipe | `wk recipes start` + `wk api …` + `curl` | agent |
| ◉ | Confirm it in Slack | open `#team-welcome` | you |
| F | Footer — "what to build next" | — | — |

---

## Step 0 — Prerequisites + install

**What you're building** (shown above step 0, always visible): the onboarding automation above, exposed as
`onboard_new_hire`, which your agent calls at the end.

**Two email addresses:** one for you, one for the demo new hire.

**Slack** (free plan is fine):
- Create a workspace with **your** email.
- Create a **public** channel called `#team-welcome`.
- Invite the **new hire's** email to the workspace, then **accept the invite from the new hire's
  inbox**. A pending invite isn't enough: the automation can't find them until they've joined.
- **Don't** add the new hire to `#team-welcome`. That's the automation's job, and if they're already
  in the channel the run fails.

**Salesforce** (free Developer Edition, `https://developer.salesforce.com/free-trials`):
- Create the org with **your** email.
- Add the new hire as a user: **Setup > Users > Users → New User**, and fill in:

  | Field | Value |
  |---|---|
  | First Name | `John` |
  | Last Name | `Doe` |
  | Email | the new hire's email (the same one invited to Slack) |
  | Alias | `jdoe` |
  | Username | the new hire's email (the same one invited to Slack) |
  | Nickname | leave the value Salesforce fills in |
  | Title | `Support Specialist` |
  | Department | `Customer Support` |
  | Role | `Customer Support, North America` |
  | User License | `Salesforce` |
  | Profile | `Minimum Access - Salesforce` |

  Then **Save**. Title and Department personalize the welcome message.
- Salesforce emails the new hire a link to **set their password**. Open it from their inbox and set one.

**Install `wk` (1.1.0 or later):**

```bash
# macOS / Linux
brew install workato-devs/tap/wk
# Windows
scoop bucket add workato https://github.com/workato-devs/scoop-bucket
scoop install workato/wk

wk version            # needs 1.1.0+ (brew upgrade wk / scoop update wk)
```

**No Workato account?** Sign up free: `https://app.trial.workato.com/users/sign_up_trial?utm_term=sign_in`
— a Developer Sandbox workspace.

**AIRO is a 30-day free trial on trial workspaces.** The Projects page shows a banner with the days
left. Run the test while it's active.

---

## Step 1 — Create an API client & token (Workato UI)

The agent does all of its work through one API client token. Using that token, it will:
- Use AIRO to build the Workato recipe
- Use the `wk` CLI for everything AIRO can't do: create the project, start the recipe, expose it as an
  endpoint, and test it

The client role decides what that token can reach, so it needs the permissions below. In Workato:

1. **Workspace admin → API clients → Client roles → Add/Create Client role**
   - In the top left corner, rename the role to `quickstart-role`.
   - Give the role these permissions:
     - **Admin** → Workspace details, so `wk` can sign in to the workspace
     - **Projects** → Project Assets → Recipes, Projects & Folders, Connections, and Jobs, so the agent
       can create the project, check connections, start the recipe, and read job logs if a run fails
     - **Tools** → AIRO MCP tools → AIRO MCP Server, so the agent can use AIRO to build the recipe
     - **Tools** → API platform → Collections & endpoints, and Clients & access profiles, so the agent
       can turn the recipe into a live endpoint and create the key it calls it with
   - Click **Save**, then go back to **Workspace admin → API clients**.
2. **Workspace admin → API clients → Create API client**
   - **Name:** `quickstart-client`
   - **Client role:** `quickstart-role`, the role you just created
   - **Project access:** All projects for now. The agent creates a new project in step 4.
   - **Allowed IPs:** skip
   - Click **Create client**.
3. **Copy the token.** It starts with `wrka`. It's shown once. The tester pastes the
   whole token, prefix included, into the terminal in steps 2 and 3.

**Keep it private.** With AIRO MCP Server on the role, the token acts as the **workspace owner** across
the whole environment, regardless of the role's other settings (docs.workato.com/en/airo/mcp.html).
Never paste it into chat or commit it.

---

## Step 2 — Authenticate `wk`

This connects the `wk` CLI on the tester's computer to their Workato account, using the token from
step 1.

```bash
wk auth login --region trial
# prompts, in order:
#   API token:      paste the full wrka… token (hidden as you paste: the cursor doesn't move)
#   Environment:    name it yourself (e.g. dev)
#   Profile name [trial-<workspace>-<env>]:   Enter to accept, or type your own

wk auth status     # verify connectivity
```

What you might see:
- **`401 missing_privilege` at login** → the role is missing **Admin → Workspace details** (login calls
  `GET /users/me`). Add it and log in again.
- **Without `--region`**, `wk` 1.1.0 asks for the region after the token and defaults to `trial` for a
  `wrkatrial-` token. Older `wk` versions 401'd before the token prompt; that's why the page passes the
  flag and requires 1.1.0.

---

## Step 3 — Connect your agent to AIRO

Connect AIRO, an MCP server with Workato build tools. The agent uses AIRO to build the recipe and the
`wk` CLI (step 2) for what AIRO can't do, like creating a project.

Save the token in an environment variable first. It's the same `wrka` token used in step 2.

```bash
export WORKATO_API_TOKEN="<your-token>"
claude mcp add --transport http workato-airo-mcp-server https://app.trial.workato.com/airo_mcp \
  --header 'Authorization: Bearer ${WORKATO_API_TOKEN}'
# single quotes on purpose: Claude Code stores the reference and reads the variable when it connects
```

Other agents: same URL + `Authorization: Bearer <token>` header in their MCP config
(docs.workato.com/en/airo/mcp/connect.html). Paid workspaces use their data center's URL.

**Check:** ask the agent *"List my Workato projects."* On a brand-new trial it finds none. That's a pass.

Things to watch (not yet confirmed on a fresh machine):
- Whether the agent needs a restart to see the new MCP server.
- Whether `WORKATO_API_TOKEN` must be exported in the same terminal the agent is launched from, or
  added to the shell profile.

The page uses the API-token route. OAuth to AIRO doesn't work on a Developer Sandbox ("does not support
dynamic client registration"), so it isn't offered.

---

## Step 4 — Have your agent create a project

Prompt on the page:

> "Use wk to create a new Workato project called quickstart, then tell me its folder ID."

AIRO can't create projects or folders; the agent does it with `wk`. A top-level `wk folders create`
makes a **project** (`wk folders list --projects` shows it with a project ID).

Check: open Workato and confirm a new `quickstart` project is in your workspace. This is the first
proof that `wk` works and points at the right workspace. `wk auth status` shows the active profile and
its workspace at any time. (An early run used the wrong profile.)

---

## Step 5 — Create your connections (Workato UI)

Neither AIRO nor `wk` can create these: Salesforce and Slack sign in with OAuth in a browser. (The
Developer API can only create an OAuth connection if handed its tokens; otherwise it makes a
disconnected "shell" connection.)

In the `quickstart` project: **Create → Connection**, for each app:
- **Salesforce:** **Connect** → log in with **your** Developer Edition username and password.
- **Slack:** **Connect** → **Allow**.

Sign in as **you**, not the new hire. Check each connection's **Location** is the `quickstart` project.

If this step is skipped, the agent stops before building: `wk connections list` and AIRO both come back
empty, and it asks you to create them.

---

## Step 6 — Prompt your agent; AIRO builds the recipe

The verbatim prompt on the page:

> "Build a Workato automation that takes a new hire's email, looks up their User record in Salesforce,
> finds their title and department, adds them to the #team-welcome Slack channel, and posts a welcome
> message introducing them to the team. Expose it through an API-endpoint trigger named
> onboard_new_hire, then deploy it and call the live endpoint to confirm it works end to end."

What AIRO built on the verified run (it may vary between runs):

| # | Step |
|---|------|
| trigger | API Platform **receive request** (the `onboard_new_hire` API-endpoint trigger), body `{ email }` |
| 1 | Salesforce **search_sobjects** on `User` by `Email`, fields incl. `Name`, `Title`, `Department` |
| 2 | If no user found → **return response 404** (`status: not_found`) |
| 3 | Slack **get_user_by_email** |
| 4 | Slack **invite_user_to_conversation** (channel by ID) |
| 5 | Slack **post_message_to_channel** (welcome text with name, title, department) |
| 6 | **return response 200** |

AIRO builds and validates; it does **not** start, expose, or test the recipe. There's nothing to push:
the recipe already lives in the workspace.

**AIRO doesn't ask questions.** With exactly one Salesforce and one Slack connection, it picks them
automatically. Any questions come from the **agent**: typically which email to test with (answer with
the demo new hire's), and a heads-up that the test posts for real in `#team-welcome`.

---

## Step 7 — Your agent starts, exposes & tests the recipe

The tester runs nothing here. Once AIRO finishes, the agent does this on its own with `wk`, from the
step 6 prompt.

```bash
wk recipes start <recipe-id>     # start the recipe (id from AIRO's build summary, or `wk recipes list`)

# 1. Create a collection: a container for endpoints, with its own base URL. Prints <collection-id>
wk api collections create --name "Onboarding API" --json
# 2. Create an endpoint: POST /onboard in that collection, wired to the recipe. Prints <endpoint-id>
wk api endpoints create endpoint.json --collection <collection-id>
# 3. Turn the endpoint on (new endpoints start inactive)
wk api endpoints enable <endpoint-id>
# 4. Create a client: the caller allowed to use that collection. Prints <client-id>
wk api clients create --name "Onboarding" --collections <collection-id>
# 5. Create a key: the client's secret for calling the endpoint. Shown once; saved privately, never in chat
wk api clients keys create <client-id> --name selftest --json
```

`endpoint.json` = four fields the agent writes: `name`, `method` (`POST`), `path` (e.g. `onboard`),
`flow_id` (the recipe's ID). Not shown on the page; here for debugging.

The self-test:

```bash
curl -X POST https://apim.trial.workato.com/<handle>/<collection-slug>/onboard \
  -H "API-TOKEN: <key>" -H "Content-Type: application/json" \
  -d '{"email":"<new-hire-email>"}'
```

Response on the verified run (field names may differ if AIRO builds it differently):

```json
{"status":"ok","message":"Added <Name> to #team-welcome and posted a welcome message",
 "name":"…","title":"…","department":"…","slack_user_id":"U…","message_ts":"…"}
```

An email with no Salesforce user returns **404** `{"status":"not_found", …}`.

What you might see:
- **`401 missing_privilege` at `wk api clients create`** → the role is missing **Tools → API platform →
  Clients & access profiles**.
- **HTTP 500, Slack `cant_invite_self`** → the new hire's email is the tester's own. Use the second email.
- **HTTP 500 at the invite step on a re-run** → the new hire is already in `#team-welcome`. Remove them
  from the channel (or use a fresh new hire) before calling again.
- **Debugging a failure:** `wk recipes jobs list <recipe-id>` and `wk recipes jobs get <recipe-id> <job-id> --json`
  show per-step input/output/errors.

---

## ◉ Confirm it in Slack

Open `#team-welcome`: the new hire was added, and a welcome message names them with their title and
department.

Possible snag (on the page in this step):
- **The welcome message shows `<@U…>` instead of the new hire's name** → tell the agent: *"The Slack
  message shows the raw user ID instead of their name. Use the new hire's name from Salesforce in the
  welcome message."* Then call the endpoint again with a fresh new hire, or remove the current one from
  `#team-welcome` first.

**What success looks like** (the box at the bottom of this step): the agent calls `onboard_new_hire`
over HTTP, gets a successful response, and the new hire appears in `#team-welcome`.

The page no longer has an "If your agent gets stuck" section; the one redirect above lives in this step.
The five skills-era redirects (callable recipe/genie skill instead of an endpoint; Salesforce
`MALFORMED_QUERY` from reserved keys in `extended_input_schema`; `invite_user_to_conversation` + channel
ID; Slack `body` wrapper; `wk auth login --region`) were removed after checking the AIRO-built recipe
and the `wk` 1.1.0 source: AIRO got each right unprompted, and `wk` 1.1.0 fixed the region issue.
They're in git history. **Add new snags to the matching step as test runs turn them up.**

---

## Footer — What to build next

The section is intentionally empty on the page for now. The old cards pointed at connector skills, which
Path 1 doesn't use. Content to be decided.

---

## Pre-test checklist (the stranger's fresh machine)

- [ ] `wk version` shows **1.1.0 or later**. No linter, skills clone, or visualizer needed for Path 1.
- [ ] A Workato trial workspace with **AIRO's trial active** (banner shows days left).
- [ ] **Two email addresses**: the tester's and the demo new hire's.
- [ ] **Slack:** workspace created with the tester's email; public `#team-welcome` exists; the new hire
      **accepted** the workspace invite and is **not** in `#team-welcome`.
- [ ] **Salesforce Developer Edition:** org created with the tester's email; a **User** for the new hire
      with the same email as Slack, **Title** and **Department** set, password set from the email link.
- [ ] **API client role** has every permission in step 1; the API client has **All projects** access.
      Token copied once and kept out of chat.
- [ ] The tester can launch their agent from a terminal where `WORKATO_API_TOKEN` is set.

## Success criterion

✅ The agent's `curl` to `onboard_new_hire` returns **HTTP 200** with `"status":"ok"`, **and** in Slack
the new hire is in `#team-welcome` with a welcome message showing their **name, title, and department**.
The only human steps were the ones the page assigns to "you".
