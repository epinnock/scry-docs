# MCP Server

The Scry MCP server puts your indexed components in front of an AI assistant. Ask Claude, Codex, Cursor, the Figma agent or any [MCP](https://modelcontextprotocol.io/) client for "the date picker we already have" and it searches your Storybook builds — by text, or by an image of a design — and answers with the component, the file to import, and a screenshot.

It is a remote server: nothing to install, and it sees only the projects your account can already read.

## Connect it

To have your coding assistant configure the connection, install the
[Scry setup skill](/guide/skill) and ask **“Connect Scry MCP only.”** The skill
reuses your project settings and checks an authenticated, project-filtered
search. Follow the manual steps below if you prefer to configure it directly.

The server lives at `https://mcp.scrymore.com/mcp`.

### Claude Code

```bash
claude mcp add --transport http scry https://mcp.scrymore.com/mcp
```

### Codex

The Codex CLI, the Codex IDE extension and the ChatGPT desktop app share one config file, `~/.codex/config.toml`. Add Scry in any of them and the other two see it too.

**From the terminal:**

```bash
codex mcp add scry --url https://mcp.scrymore.com/mcp
```

Codex detects that Scry uses OAuth and starts sign-in straight away: it prints a URL, and opens it if it can. Sign in with the Scry account that can see your project. The terminal then prints `Successfully logged in.`

If sign-in was interrupted, or you need to switch accounts later, run:

```bash
codex mcp login scry
```

**From the IDE extension or the desktop app:**

1. Open the gear menu in the IDE extension, or **Settings** in the app.
2. Select **MCP servers**, then **Add server**.
3. Name it `scry`, choose **Streamable HTTP**, and paste `https://mcp.scrymore.com/mcp`.
4. Select **Authenticate** and sign in.

Either route leaves this in `~/.codex/config.toml`:

```toml
[mcp_servers.scry]
url = "https://mcp.scrymore.com/mcp"
```

Check the connection with `codex mcp list`: `scry` should show `enabled` with `OAuth` in the Auth column. Inside a session, `/mcp` lists the server and its tools.

**Tool approval.** By default Codex asks before every MCP tool call. None of the search tools change your projects, so you can let them run without prompting. `delete_capture` does delete one of your Snip captures, so keep it on **Ask to run** if you would rather confirm each deletion:

```toml
[mcp_servers.scry]
url = "https://mcp.scrymore.com/mcp"
default_tools_approval_mode = "approve"
```

You need this setting for `codex exec` and other non-interactive runs. They cannot show a prompt, so a Scry call fails with `MCP tool call requires approval, but approval policy is never`.

Try it:

> Use the scry MCP server: run whoami, then search_components for "primary button" in this repository's Scry project.

### Figma agent and Figma Make

Add Scry as a custom connector and the Figma agent or Figma Make can look up components your team has already built while you design.

**Before you start:**
- Custom connectors need a paid Figma plan and edit access to the file.
- On Organization and Enterprise plans, an admin can turn custom connectors off.
- By default, only admins can create custom connectors.

1. In a Figma agent or Figma Make chat, click **Add context**, hover **Connectors**, and select **Manage**.
2. Open the **Created by you** tab and click **Create**.
3. Enter **Scry** as the name. Icon, tagline and description are optional.
4. Paste `https://mcp.scrymore.com/mcp` as the MCP server URL and click **Create**.
5. Leave **Advanced settings** empty. Scry registers Figma as an OAuth client automatically, so there is no client ID, secret or API key to enter.
6. Click **Connect** on the Scry connector and sign in with your Scry account.
7. Review the tools and switch on the ones you want. Figma turns write tools off by default. Scry's tools may appear in that group even though they only read, so turn on `search_components`, `search_by_image`, `get_component_screenshot` and `whoami`. To use Snip captures there too, add `latest_capture`, `get_capture` and `list_captures`.

For each tool, choose **Ask to run**, **Always run** or **Never run**. The connector is visible only to you unless an admin publishes it to the organisation.

**Give the agent your project id.** A coding assistant can read `project_id` from your repository, but the Figma agent has no repository to read. Without an id it searches every project your account can read (see [Scope](#scope-the-thing-to-get-right) below). Copy the id from your project's dashboard URL, `dashboard.scrymore.com/projects/<id>`, and put it in the prompt:

> Search Scry project `<id>` for the card component we already have, and show me its screenshot.

### Claude Desktop, Cursor, and other clients

Clients that speak stdio reach a remote server through [`mcp-remote`](https://www.npmjs.com/package/mcp-remote). Add this to the client's MCP config — for Claude Desktop that is `~/Library/Application Support/Claude/claude_desktop_config.json` on macOS:

```json
{
  "mcpServers": {
    "scry": {
      "command": "npx",
      "args": ["mcp-remote", "https://mcp.scrymore.com/mcp"]
    }
  }
}
```

Restart the client. On the first tool call a browser window opens for sign-in; approve it and the tools appear. The server issues its own token to the client, so your Scry session is never handed to the assistant.

Run `whoami` to confirm which account you are connected as.

## Scope: the thing to get right

Search is only as useful as its scope, and the default is broad.

**Pass `project_id` whenever you know it.** Results are then that project's components only. The id is usually in the repository already — `.scry/config.json`, `.storybook-deployer.json`, or `SCRY_PROJECT_ID` in `.env` or CI config — so an assistant can normally find it without asking you.

**Without `project_id`, the search spans every project your account can read.** That includes unrelated codebases, and a component from another repo is not safe to import. Omit it deliberately, not by accident.

With a `project_id` you can also choose how far to look:

| `scope` | Searches |
| --- | --- |
| `project` (default) | That project only. Never widens — an empty result means this project has no match |
| `org` | Also other projects in the same organisation, where the owner opted in to discovery and you can read them |

`org` results are flagged `crossProject: true`. They answer "does this already exist anywhere in our design system?" — but they may not be importable from the repository you are in.

## Tools

| Tool | Use it for |
| --- | --- |
| `search_components` | Find components by text. Hybrid semantic + keyword search |
| `search_by_image` | Find components that look like an image — a screenshot, a mockup, a Figma export |
| `get_component_screenshot` | Fetch a result's screenshot as an image the assistant can actually look at |
| `generate_image` | Generate a reference image from a prompt, optionally guided by reference images |
| `whoami` | Which account is connected |
| `latest_capture` | The screenshot you just took with [Scry Snip](/guide/scry-sync/snip) |
| `get_capture` | One Snip capture by id, yours or one shared with you |
| `list_captures` | Your recent Snip captures, or the ones shared with you, as text |
| `delete_capture` | Delete one of your own Snip captures (permanent) |
| `simulator_*` (20 tools, plus [two for GitHub projects](/guide/simulator-github)) | Build and test an Expo / React Native app in the [browser simulator](#build-an-app-in-the-browser-simulator) |

`search_by_image` takes base64 (up to 10MB, data-URI prefix optional) and accepts an optional text query alongside it for a hybrid match. Both searches return at most 50 results per page.

The four capture tools read the screenshots you take with [Scry Snip](/guide/scry-sync/snip): ask "fix the screenshot I just took" and the assistant fetches your newest snip. They only return snips you took or that someone shared with you. `delete_capture` is the one Scry tool that deletes something, so an assistant should use it only when you ask. See [the tools reference](/services/mcp-server/tools#capture-tools).

`generate_image` takes an optional `aspect_ratio` (`1:1`, `2:3`, `3:2`, `3:4`, `4:3`, `4:5`, `5:4`, `9:16`, `16:9`; if left out, the model picks the shape) and `quality` (`fast` or `quality`). Image generation and search use [credits](/guide/credits); at zero credits `generate_image` and image search are refused with a link to the Credits page, and text search falls back to keyword search.

## Build an app in the browser simulator

The browser simulator runs an Expo / React Native app on an iPhone-style screen in your browser, with no Mac or phone needed. With the `simulator_*` tools an assistant can make a project, write its files, and then look at the screen, tap, type and scroll to check its own work. For example:

> Make a tip calculator in the Scry simulator and check that it works.

1. The assistant calls `simulator_start` and gives you a link.
2. **Open the link and keep the tab open.** The app builds and runs in that tab, signed in as the same Scry account the assistant is connected with.
3. The assistant waits for `simulator_status` to say `ready`, then edits files and uses the app. You see each change as it happens.

With the tab closed the assistant can still read and write files and add pictures, but it can't see or use the app. It works only on projects in workspaces you belong to, and it needs a role that can edit them. It writes files one at a time and can't read a folder from your computer by itself.

If the assistant doesn't have these tools yet, reconnect the Scry connector or start a new session. Clients read the list of tools when they connect. All 20 tools are in [the tools reference](/services/mcp-server/tools#simulator-tools). Projects from GitHub have [two more](/guide/simulator-github).

### Add pictures to your app

An assistant can save a picture into your simulator project. It then shows in the app and on your phone, and it is part of your download. It can copy:

- a picture it made with `generate_image`
- a [Scry Snip](/guide/scry-sync/snip) capture of yours, or one shared with you
- an old Scry picture link, even one that has stopped working

For example:

> Add a photo to the salmon recipe.

The assistant saves the picture, then adds one line of code that uses it. Scry does not fetch pictures from other web addresses. You need edit rights on the project.

::: warning Copying a snip shares it
Once a private snip is in a project, everyone who can open the project can see it, and so can anyone you give the phone code, the download or a GitHub pull request.
:::

Limits:

- PNG, JPEG and WebP. The file name you save to ends in `.png`, `.jpg` or `.webp`.
- The picture you copy can be up to 20 MB and 50 million pixels.
- The saved file can be up to 1.5 MB. Large pictures are made smaller: 1200 pixels on the longest side, or another size up to 2048 if the assistant asks. A large PNG photo may still be too big, so use `.jpg` or `.webp`.
- Location and camera details are removed.
- Each person can add 30 pictures a minute. The project's 200 MB limit still applies.

Picture files can't be written as text.

### Change the phone

Ask your assistant to use another iPhone, or to switch between light and dark:

> Change to the iPhone Duo and take a screenshot.

The phone in your tab changes. There are 34 iPhones to choose from.

- **Changing the model restarts the app.** What you typed or counted is lost. Switching light or dark does not restart it.
- A note says "Your agent changed the phone to" and the phone's name, with a **Back to** button for the phone you had.
- The phone stays the same in that tab when the page reloads. A new tab starts on iPhone 18 Pro.
- Your tab must be open. If you have several, the newest one changes. It never changes a teammate's phone.
- If a name could mean several phones, nothing changes and the assistant is told the choices.

### When your agent stops listening to Studio chat

Studio chat lets you pair an agent with Studio and write to it there. The agent hears a message only while it is listening. If it stops, Studio says **Not listening**.

1. Press **Copy sentence**. It copies `Listen to Studio chat again for project <project id>`.
2. Paste it to the same agent.

You can write a message while you wait and press **Send when it listens**. Studio holds one message for each conversation and sends it when that agent listens again. Press **Cancel** to take it back.

- The message stays in that browser tab only. Closing the tab loses it.
- After 30 minutes it becomes a draft and is not sent by itself.
- Disconnecting or signing out clears the message and your draft.
- If the agent is paired again without you disconnecting, the message becomes a draft and is never sent by itself.
- If the agent says it lost its private code, disconnect and pair again. Copy your message first.

## One result per screen

Each time a build is indexed, its screens are indexed again and the older copies stay. A search without a `project_id` could therefore show the same screen once per deploy, and the assistant would preview the same image several times.

By default `search_components` and `search_by_image` return each screen once, as its newest indexed copy, and say how many copies they stand for:

> Versions: 4 indexed (showing newest, build a1b2c3d)

The summary line also says how many older copies were folded. A screen is never dropped: one that exists only in an older build is still returned once, marked stale. To see every copy, for example to compare a screen across deploys, ask the assistant to search with `versions: "all"`.

## Reading a result

A result carries more than a name and a score:

```json
{
  "name": "StorybookConnection",
  "score": 19.46,
  "description": "This is an onboarding/connect panel for linking a Storybook instance…",
  "sourcePath": "src/features/settings/StorybookConnection.tsx",
  "storyPath": "src/features/settings/StorybookConnection.stories.tsx",
  "storyTitle": "Features/Settings/StorybookConnection",
  "variant": "Disconnected",
  "projectId": "…", "crossProject": false,
  "buildId": "…", "buildSha": "ea816a7…", "storyId": "features-settings-storybookconnection--disconnected",
  "indexedAt": "2026-09-11T21:52:19.231Z",
  "versionCount": 3,
  "latestBuildId": "…", "freshness": "fresh", "freshnessReason": "matches_current_build",
  "screenshotUrl": "https://…"
}
```

Four fields matter more than they look:

- **`sourcePath` is what you import.** `storyPath` is the `.stories` file the screenshot was captured from — importing that is a common mistake.
- **`freshness`** says whether the row came from the project's current build. `fresh` means it matches `latestBuildId`; anything else means the index is behind the code, and `freshnessReason` says why. A row indexed before build tracking shipped reports `unknown` until its project is re-indexed.
- **`versionCount`** is how many indexed copies of this screen exist, including the one shown. Above `1`, older copies were folded into it; pass `versions: "all"` to list them.
- **`screenshotUrl` is presigned and expires in an hour.** Use `get_component_screenshot` rather than storing the URL.

## Troubleshooting

**The client shows no tools, or every call fails with 401.** The sign-in did not complete. Trigger any tool to reopen the browser flow, and check you approved it for the account that can see the project. In Codex, run `codex mcp login scry`. In Figma, click **Connect** on the connector again.

**Codex sign-in on a remote machine ends on a page that won't load.** Codex waits for the sign-in redirect on `127.0.0.1` on the machine where Codex runs. If your browser is on another computer, as with SSH or a dev box, the final redirect can't reach it. Copy the full URL from the browser's address bar, then request it on the Codex machine while `codex mcp login` is still waiting:

```bash
curl "http://127.0.0.1:<port>/callback/…"
```

Codex prints `Successfully logged in.`

**Codex: `MCP tool call requires approval, but approval policy is never`.** A non-interactive run tried to call a Scry tool that needs approval. Set `default_tools_approval_mode = "approve"` under `[mcp_servers.scry]`; see [Codex](#codex).

**Figma: the Scry tools are there but never run.** They are probably switched off. Open **Manage** on the connector and turn them on.

**`RATE_LIMITED`.** The server allows 60 requests per minute per user. Wait and retry.

**`PROJECT_REQUIRED` or `PROJECT_HAS_NO_ORG`.** `scope: "org"` needs a `project_id`, and the project must belong to an organisation. Use `scope: "project"`.

**Results look out of date.** Check `freshness` on the rows. Hosting a build and indexing it complete separately, so a Storybook can be live while the index still describes the previous build.

**An empty result with `scope: "project"`** means that project genuinely has no match. It never silently falls back to a wider search, so an empty answer is information.

## Privacy and data

The server searches only what your account can already read, and enforces the same project visibility and membership rules as the dashboard. Your Firebase session stays on the server — the MCP client receives a separate token scoped to MCP, and screenshots are handed out as short-lived presigned URLs rather than public links.

## What the Scry MCP server records

For each tool call we record the tool name, whether it succeeded or failed (with the error code), how long it took, the MCP client name and version, the protocol version, the model name if the client reports one, which argument names were present, and the size of the response.

We never record argument values or response bodies. Your account id is hashed, and no emails or keys are recorded.

Tools may accept two optional arguments: `context`, which says why the agent is calling the tool, and `conversation_id`. Before `context` is stored, emails, URLs, keys, phone numbers and IP addresses are removed and the text is cut to 300 characters. We use it only to understand what agents try to do. Agents do not have to send either argument.

The `get_more_tools` tool lets an agent describe a capability Scry is missing.

We use this data to improve the tools. It is stored in our own logs and in our product analytics provider.

## Feedback

Something not working, or a tool you wish existed? Tell us on the [feedback form](/feedback) or email <feedback@scrymore.com>.

For how the server is built and deployed, see the [MCP Server service docs](/services/mcp-server/).
