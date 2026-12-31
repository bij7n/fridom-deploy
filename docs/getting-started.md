# Getting started with Fridom Deploy

Fridom Deploy prepares your app on your Mac and deploys it to your own VPS.
The main flow is **Project → Apps → Settings → Server → Deploy**. You can return
to a saved project later to update it or use its supported operations.

[Download the latest release](https://github.com/bij7n/fridom-deploy/releases/latest)
· [Back to Fridom Deploy](../README.md)
· [Report a problem](https://github.com/bij7n/fridom-deploy/issues/new?template=bug-report.md)

## What to have ready

| You need | Details |
| --- | --- |
| An Apple Silicon Mac | At least 16 GiB RAM, three logical CPUs and 50 GiB available storage on the relevant app/cache/temporary volumes. The isolated builder reserves 8 GiB RAM and a 40 GiB disk. |
| macOS and build prerequisites | The app declares macOS 14 as its minimum; compatibility with that oldest version remains unverified. Apple's Command Line Tools/Python and Rosetta must be available. |
| Your app folders | Start with a small HTTP app you own and can redeploy. A Git repository is optional. |
| A fresh supported VPS | Ubuntu 26.04 `amd64`, an SSH address and port, an authorized username, and a password or key file. |
| Internet access | Initial build/runtime downloads, app dependencies and optional model downloads need a connection. |

You do not need a separate installation of Docker Desktop, Lima, Bun, Node or Go
to run the packaged app. Keep your Mac awake and connected to power during
preparation and transfer. The [release notes](releases/v1.0.0.md) describe current
compatibility and acceptance limits.

## Install the app

1. Open the [latest release](https://github.com/bij7n/fridom-deploy/releases/latest)
   and download **Fridom-Deploy-v1.0.0-macos-arm64.zip**. The release also includes
   **SHA256SUMS** and **manifest.json** for checking the download.
2. Extract the ZIP and move **Fridom Deploy.app** to **Applications**.
3. Open the app in Finder. Version 1.0.0 is ad-hoc signed and not notarized, so
   macOS may block the first open. For a download you trust, use **System Settings
   → Privacy & Security → Open Anyway** when macOS offers it. There is no need to
   disable Gatekeeper. If that option is unavailable, report the exact message.
4. Complete any macOS prompts for the required build tools or Rosetta yourself.
   On first run, choose an optional local model or **Continue without AI**.

For checksum instructions and more installation detail, see
[Installing and testing Fridom Deploy](testing.md). When updating, replace the
app in Applications and keep your existing profile, saved credentials and
operation history.

## 1. Choose your apps

Choose **File → New Deployment**, then select the folder or folders containing
your apps. Review what Fridom Deploy finds and select the apps to include.
Open an app's **Details…** for its supported build choices.

![Detected example apps in Fridom Deploy's dark appearance](../assets/screenshots/choose-apps-dark.png)

*An actual native preview with example projects. These examples demonstrate the
interface; they do not establish support for every app using those frameworks.*

The app looks for the requirements it can determine from your source metadata.
Required reviews and incomplete scans appear with a nearby action and block
the next step. Follow those actions before continuing.

### When your source needs a fix

Choose the affected app under **App for source instructions**, then use
**Open instructions** in **Code changes & recheck**. Copy the numbered prompt to
your own coding agent, let it make the changes in your app and then return to
Fridom Deploy. Choose **Check again** to refresh the analysis.

Fridom Deploy never edits the selected source folders. Preparation uses an
isolated copy. Rechecking changes also invalidates preparation that belongs to
an older version of your source.

## 2. Review settings

In **Settings**, open **Variables** to review the values your apps need. Variables
are grouped by app, and required or unresolved items appear first.

If you selected a local model, it suggests unresolved variable usage from names
and framework metadata before the protected editor opens. Existing choices are
preserved. With No AI, private defaults are clearly labeled. You can change a
suggestion before saving.

| Usage | What it means |
| --- | --- |
| Runtime private | Available to the running app; keep server credentials and other secrets private. |
| Public build | Can be included in the website or browser assets. Use only values intended to be public. |
| Build secret | Needed privately during a supported build. It should not be published in app assets. |

Enter required values in the protected editor and choose **Save settings**.
Importing local settings is an explicit action. Your model receives metadata,
not variable values or server credentials.

If your app needs PostgreSQL, review the available connection choices. The
managed option explains its private connection and data effects before use;
an existing external database remains your responsibility to operate and back
up. General database migration and backup/restore workflows are not yet
implemented.

## 3. Connect your server

Review the app's resource recommendation, then add or select a saved server.
Use a fresh supported VPS for your first deployment.

1. Enter the server address, SSH port and authorized username.
2. Choose **Connect with password or key**. Enter passwords and passphrases only
   in the protected native window, or select a key with the file picker.
3. Compare the displayed SSH fingerprint with your VPS provider's information
   before accepting it.
4. Review and complete any required server setup. A fresh server may first need
   a separately reviewed package-list refresh, followed by the installation plan.

The connection is saved for later use. Continuing from Server checks the target
and opens Deploy; it does not start a build or deploy an app.

## 4. Prepare and review

Choose **Prepare apps** on Deploy. Fridom Deploy snapshots the selected source,
builds it in an app-owned isolated environment, verifies the resulting image and
checks declared HTTP startup. Progress and recorded checkpoints stay visible;
technical evidence is available in the disclosure.

Resolve any required attention before proceeding. Before the final confirmation,
review:

- The exact server and apps in this release.
- Which connections are public and which stay private.
- Data, credentials and lifecycle jobs the release creates or uses.
- The prepared artifacts, resource requirements and available recovery options.

Choose **Deploy** when those effects match your intent. A successful preparation
is not a deployment, and an HTTP readiness check does not test every feature
inside your app.

## 5. Use your project workspace

Open the saved project to follow the operation and use the actions available for
that app. **Check app**, **Logs** and **Open app** help you inspect the result;
private access uses an authenticated SSH preview.

![Saved example projects in the Fridom Deploy workspace](../assets/screenshots/workspace-dark.png)

*This native workspace preview uses synthetic projects and statuses. Its
“Deployment verified” example is demonstration data, not a live deployment
receipt.*

Deployment output contains recorded stages and server checkpoints. Service logs
are bounded and redacted; raw build/SSH terminal streaming is not included.
After deployment, test your app's actual behavior, including its important
integrations. Workspace checks are on demand, not continuous monitoring.

For a later update, change your own source and choose **Deploy update** from the
saved project. Review and confirm the new release, then verify the changed app.
Keep the earlier operation history.

## Local models and appearance

AI is optional and local-only. Open **Fridom Deploy → Local models** at any time
to download, select or remove a model, or choose No AI. Skipping the first-run
download keeps AI off. Source discovery, preparation, source-fix instructions and
deployment still work without a model. Larger reviews use several bounded local
passes automatically.

**View → Use System Appearance** follows macOS light and dark mode. The View menu
also provides a persistent light or dark override.

![Example app selection using the light appearance](../assets/screenshots/choose-apps-light.png)

## When something needs attention

| What you see | What to do |
| --- | --- |
| Incomplete source scan | Select the app's own folder if the original selection is too large. After external fixes, choose **Check again**. |
| A variable needs review | Open Variables from the highlighted item, review usage, supply any required value and save. Keep secrets out of public build values. |
| Preparation failed | Read the visible reason and source instructions. Resolve the cause and prepare again before reviewing a release. |
| Server connection failed | Check the saved address, server power and SSH access. Review a changed fingerprint instead of accepting it automatically. |
| Deployment was interrupted | Reopen the project or Activity and use **Reconnect** for the same operation. Lost SSH does not prove failure or cancellation; avoid starting a replacement operation to guess. |
| Local AI is unavailable | Check Local models, select a smaller model or continue with No AI. |

## Useful shortcuts

| Action | Shortcut |
| --- | --- |
| New deployment | ⌘ N |
| Connect server | ⇧ ⌘ N |
| App settings | ⌘ , |
| Local models | ⇧ ⌘ M |
| Projects / Servers / Activity | ⌘ 1 / ⌘ 2 / ⌘ 3 |
| Backups / Connections | ⌘ 4 / ⌘ 5 |
| Help | ⇧ ⌘ H |

Menu navigation preserves the current draft and does not bypass a required
review or start a server operation.

## Get help

Use **Help → Fridom Deploy Help** for the offline guide. For more detail, read the
[release notes](releases/v1.0.0.md) or
[installation and testing guide](testing.md).

To [report a problem](https://github.com/bij7n/fridom-deploy/issues/new?template=bug-report.md),
include the app version, macOS version, Mac chip, visible step and error code.
Remove passwords, tokens, variable values, key files and private server details
before posting. Screenshots of the affected control are useful after checking
them for sensitive information.
