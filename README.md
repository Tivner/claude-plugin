# tivner

The cloud platform built for agent computers and agent-driven shipping. Your own dedicated server, run by an agentic DevOps engineer.

Tell Claude "deploy my app." It builds from your repo, rolls out with no gap, wires the database, attaches your domain with TLS and watches the logs until it's healthy.

🚀 Git push to production: automatic builds, no Dockerfile, health-checked rollouts\
🤖 49 typed tools: deploy, logs, metrics, shell, files, domains, variables, backups\
🖥️ Agent computers: a sandboxed Linux desktop with a browser, driven by your agent\
🗄️ PostgreSQL, MySQL, Redis, MongoDB in one call, with daily off-server backups\
📦 150 verified one-click templates: n8n, WordPress, Ghost, Open WebUI, OpenClaw\
🔒 Single-tenant by design: your server is never shared\
🛡️ OAuth scopes you choose; spending and deleting always need your approval\
⚡ Your apps keep serving even if our control plane is down

For developers and founders who'd rather ship than manage servers.

## What this plugin adds

It connects Claude to your tivner account and adds three skills:

- **Deploy and fix** (`deploy-and-fix`): deploys a service, follows it, reads the build log when it fails, fixes the cause and tries again. It stops and reports when it can't get further.
- **Add a database** (`add-a-database`): adds PostgreSQL, MySQL, Redis or MongoDB to a project and connects your app to it.
- **Check the site** (`check-the-site`): opens your deployed site in an agent computer, a Linux desktop with a browser on your own server, and tells you what it sees.

## Install it

You need a tivner account with a confirmed email address, and a server rented from tivner.

**In Claude** (web, desktop, Cowork): open [the plugin directory](https://claude.ai/directory), find tivner and add it. Until it is listed there, download this repository as a ZIP and add it under [your plugins](https://claude.ai/customize/plugins/yours) with **Add > Upload plugin**.

**In Claude Code** (2.1.337 or later): type

```text
/plugin install Tivner/claude-plugin
```

Then connect tivner: in Claude under the plugin's **Connectors**, in Claude Code with `/mcp`. You sign in at tivner and choose what Claude may do. Seeing secrets and running commands, asking for purchases and deletions, and using agent computers are off until you turn them on.

## Use it

- "Deploy my web service on tivner and tell me when it's live."
- "My last deploy failed. Find out why and fix it."
- "Add a PostgreSQL database to my shop project and connect the api service to it."
- "Open my site in an agent computer and check that the sign-up page works."

## Good to know

- An app without a volume normally switches to its new version with no gap, once that version passes its health check. A database, or an app with a volume, is briefly unreachable during a deploy.
- Renting a server, deleting a server, service, database or domain, and restoring a backup need your approval. Claude gives you a link to tivner, and you approve or decline there.

## Data

The plugin is text and one server address. It has no code, runs nothing on your computer and stores nothing.

What Claude does with tivner goes through tivner's server at `mcp.tivner.com`: the tool that is called and its arguments, such as a service's ID, a domain or the value of a variable you ask Claude to set. tivner answers with data from your account, such as deployments, logs and pictures of an agent computer's screen. Changes are recorded in your workspace's audit log. How tivner uses and keeps data is in its [privacy policy](https://tivner.com/privacy).

## Help

- Guide: [Use tivner from your AI coding agent](https://tivner.com/docs/connect-an-ai-agent)
- Support: support@tivner.com
- Security problems: [tivner.com/security](https://tivner.com/security#report)

## License

[MIT](LICENSE)
