# Cloudish

Cursor plugin that ships the [Cloudish](https://cloudish.ai/) deploy skill. Cloudish is a hosting service built for agents: it builds a container server-side and serves it at an unlisted, unguessable share link.

Deploy an app to Cloudish and get back an unlisted, unguessable share link. Cloudish builds the container server-side from a Dockerfile or source folder, so no local Docker is needed, then runs it with an optional persistent volume and reports the URL and logs.

## Install

1. Open **Cursor Settings → Plugins**.
2. Search for **Cloudish**.
3. Click **Install**.

Or run `/add-plugin cloudish` in chat.

## What it does

The `cloudish` skill walks an agent from a project folder to a running app:

- Mints a Cloudish API key with one unauthenticated call, so there is no signup step for the agent.
- Uploads the build context (a `.tar.gz`, excluding `.git` and `.env*`) and deploys it, either from a Dockerfile or detected as a source folder.
- Reports the project's share link, the build status, and build and runtime logs, and follows up when a deploy fails.
- Covers persistent volumes, secrets, replicas, credits, and selling or buying a metered API endpoint.

The skill bundles its own documentation (`credits.md`, `instances.md`, `replicas.md`, `container.md`, `minting.md`, `metering.md`, `marketplace.md`, `changelog.md`) as local files, so the agent never fetches instructions at runtime.

## What it sends

The plugin is instructions only. It has no MCP server, hooks, commands, agents, or scripts.

When you ask the agent to deploy, it uses `curl` and `tar` to call the Cloudish API at `https://cloudish.ai`:

- **Sends** your project folder as a `.tar.gz` (excluding `.git` and `.env*`), plus the project name, port, how it should run, and any env vars or secrets you ask it to set.
- **Creates** a Cloudish API key when the project has none, and sends that key only to `cloudish.ai`. The key is never printed to chat, source code, or logs.
- **Reads** build and runtime logs from `cloudish.ai`, and may request the deployed app's own URL at `<name>.cloudish.app` to check it answers.

Deployed apps are served at an unlisted share link: a random 128-bit hostname, not a listed public address. Credits are prepaid and metered per second, so spend never exceeds the key's balance; a human can sign in and claim the key and the apps it deployed at any time.

## Docs

- Website: https://cloudish.ai/
- Skill source: https://github.com/cloudishai/skills/tree/main/skills/cloudish

Logo is the Cloudish logo from the vendor's plugin submission.

## License

MIT
