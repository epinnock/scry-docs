# Open an app from GitHub

You can open an Expo app from a GitHub repository in the browser simulator, change it there, and send your changes back as a pull request. Scry never merges anything and never writes to your own branches.

## Before you start

- **You need write access** to the repository on GitHub.
- **The app must be an Expo app** with its own lockfile in the same folder as its `package.json`. An app in a subfolder works. An app that shares one lockfile with others at the top of the repository does not open yet.
- **Size limits** count the app's folder only: 200 MB and 50,000 files.
- Folders that use Git LFS or submodules do not open yet.

## Connect GitHub

1. Open **Browser simulator** in the dashboard and press **New project**.
2. Choose **From GitHub**, then **Connect GitHub**.
3. On GitHub, choose the repositories Scry may see. You can pick one, a few or all of them.

GitHub sends you back to the same window. To change the list later, use **Choose repositories on GitHub** there.

If an organization owns the repository, GitHub may ask one of its owners to allow Scry first. Connect again once they have.

This connection is separate from Scry Link. Connecting one does not connect or change the other.

## Open the app

Choose the **Repository**, the branch and the **App folder**. Scry lists only folders where it found an Expo app. Press **Create project**, and the files start coming in.

::: warning Private repositories
Everyone in your Scry workspace can read the project's code. While the phone QR code is shared, anyone who has the code can read it too.
:::

## Send your changes

Files you changed are marked in the file list. When you are ready:

1. Press **Review changes** and look through the files.
2. Write a title, and a note if you want one.
3. Press **Open pull request**.

Scry makes a new branch whose name starts with `scry/` and opens a pull request into the branch you started from. While that pull request is open, your next send adds a commit to it.

- **Someone else pushed to the pull request's branch.** Scry does not add to it. You can open a new pull request instead.
- **The pull request was merged.** Press **Get latest** first, then send your next changes.

Scry does not delete branches. You can delete a `scry/` branch on GitHub when you no longer need it.

## Let an agent send for you

An agent connected through [Scry's MCP server](/guide/mcp) can do the same with two tools:

| Tool | What it does |
|---|---|
| `simulator_github_changes` | Lists what would be sent, and the pull request if there is one |
| `simulator_send_to_github` | Opens the pull request, or adds a commit to it while it is open |

The agent is told to send only when you ask for it. Connecting GitHub, getting the latest work and choosing between two versions of a file stay with you in the studio. If you close the pull request, only you can start a new one.

## Get the latest work

**Get latest** brings in what changed on GitHub since you opened the app. Your own edits are kept.

If a file changed in both places, Scry keeps your version and asks you to choose **Keep mine** or **Use GitHub's**. You can send once you have chosen for every such file.

## What Scry leaves out

| File | What happens |
|---|---|
| `.env` files | Not brought in and never sent |
| `.npmrc` and `.yarnrc` files | Brought in with plain settings only. Passwords and tokens are removed, and the files are never sent |
| Files in `.github/workflows` | Not brought in and never sent |
| `node_modules`, `.expo` and `dist` folders | Not brought in and never sent |

These files stay as they are on GitHub. A pull request from Scry does not change them.

## What Scry can do on GitHub

The GitHub app asks to read and write code, to open pull requests, and to read basic repository details. It does not ask for access to workflow files.

To take the access away, uninstall the app on GitHub under **Settings > Applications**. Your project stays in Scry and keeps running. Sending and getting the latest work stop.

The same happens for everyone in the project if the person who connected the repository leaves the workspace.
