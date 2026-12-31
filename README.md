# Fridom Deploy

**From your app folder to your own VPS.**

A native macOS workspace that guides you through preparing, deploying and
managing your apps. Choose your folders, resolve what needs attention, connect
a server and review the release—all in one place.

[**Download for Apple Silicon · v1.0.0**](https://github.com/bij7n/fridom-deploy/releases/latest/download/Fridom-Deploy-v1.0.0-macos-arm64.zip)
· [Latest release](https://github.com/bij7n/fridom-deploy/releases/latest)
· [Getting started](docs/getting-started.md)
· [Get help](https://github.com/bij7n/fridom-deploy/issues)

![Fridom Deploy in dark mode, showing detected apps and source instructions](assets/screenshots/choose-apps-dark.png)

*Choose the apps you want to deploy and see what needs attention. This native
preview uses example projects; deployment statuses in previews are demonstration
data.*

## A clear path to deployment

**Project → Apps → Settings → Server → Deploy**

| What you do | What Fridom Deploy handles |
| --- | --- |
| Choose your app folders | Detects apps and supported build paths, then shows required fixes where you need them. |
| Review settings | Groups variables by app and protects their values. Optional local AI suggests unresolved usage; you stay in control. |
| Connect your VPS | Guides server access, fingerprint review and required setup, then saves the connection for next time. |
| Prepare and deploy | Builds an isolated copy, checks startup and presents the release effects before your final confirmation. |
| Return to your project | Keeps deployment history, supported service actions, recorded stages and bounded redacted logs together. |

Required attention stays visible and blocks the next step until it is resolved.
If your app needs code changes, copy the instructions for your coding agent,
then choose **Check again**. Fridom Deploy leaves your source folders unchanged.

## Made for your Mac

- **Light, dark or system appearance.** The interface follows macOS, with a
  persistent override in the View menu.
- **Optional local AI.** Choose a model on first run or continue with No AI.
  Model inference runs on your Mac; protected values and server credentials are
  excluded from its input.
- **Useful native menus.** Start a deployment, open saved workspaces, manage local
  models and find offline Help without searching through the app.
- **A workspace that stays with you.** Reuse project settings and saved server
  connections for later updates.

| Light appearance | Your project workspace |
| --- | --- |
| ![App selection in light mode](assets/screenshots/choose-apps-light.png) | ![Saved example projects in the dark workspace](assets/screenshots/workspace-dark.png) |

*Native UI previews with synthetic example data. The workspace's verified status
illustrates the interface, not evidence of a live deployment.*

## Your first deployment

1. **Install and open.** Download the ZIP, move **Fridom Deploy.app** to
   Applications and choose a local model or **Continue without AI**.
2. **Choose your apps.** Select the folders and review detected apps. Resolve any
   highlighted source or build requirements.
3. **Review settings.** Supply required variables, review where they are used and
   save them in the protected editor.
4. **Connect a server.** Use a fresh supported VPS, verify its fingerprint and
   review the setup the app needs.
5. **Prepare, review, deploy.** Let preparation finish, review the target and
   release effects, then confirm deployment.

Follow the [step-by-step guide](docs/getting-started.md) for installation,
source-fix instructions, variables and your first release.

## Before you download

- **Mac:** Apple Silicon, at least **16 GiB RAM** and **50 GiB available storage**
  for local preparation. Apple's Command Line Tools/Python and Rosetta are
  required; internet access is needed for initial downloads and builds.
- **macOS:** The app declares macOS 14 as its minimum; compatibility with that
  oldest version remains unverified. See the [release notes](docs/releases/v1.0.0.md).
- **Server:** A fresh Ubuntu 26.04 `amd64` VPS with SSH access. Reusing an arbitrary
  existing server is outside the current supported flow.
- **App:** A supported HTTP app using Railpack, a reviewed Dockerfile or the
  static-site template. Recorded acceptance includes individual static, Go,
  Node and Dockerfile apps; support depends on your app's requirements.

Version 1.0.0 is **ad-hoc signed and not notarized**. macOS may ask you to approve
the first open through **System Settings → Privacy & Security → Open Anyway**.
Use that normal flow for a download you trust; you do not need to disable
Gatekeeper. [Installation details →](docs/getting-started.md#install-the-app)

Recorded deployment stages and service logs are available; raw build/SSH
terminal streaming is not included. General database migration and backup/restore
workflows are still in development. The [release notes](docs/releases/v1.0.0.md)
describe current support and validation limits.

## Help and updates

Open **Help → Fridom Deploy Help** for the offline guide, or use:

- [Getting started](docs/getting-started.md)
- [Latest download and release notes](https://github.com/bij7n/fridom-deploy/releases/latest)
- [Report a problem](https://github.com/bij7n/fridom-deploy/issues/new?template=bug-report.md)
- [Installation and testing details](docs/testing.md)
- [Third-party notices](THIRD_PARTY_NOTICES.md)

For support, include your app version, macOS version and the step that failed.
Keep passwords, variable values, private keys and private server details out of
public reports.
