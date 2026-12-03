# Gatekeeper Lite: credential-safety rules for Claude

Gatekeeper Lite keeps server IPs, private IPs, RDS and other database endpoints, API endpoints, domain names, AWS account IDs, passwords and API keys out of everything Claude writes: code, docs, commits, configs and replies. Claude refers to them by placeholders like `{{SERVER_IP}}` or by environment-variable names instead. It stays silent until credentials come up.

It is made only of instructions (skills). It runs no programs, installs nothing, and makes no network requests.

## Get started

Add the plugin from the Claude directory, or in Claude Code run:

```
/plugin install gatekeeper-lite --marketplace loverobusta/gatekeeper-lite
```

The rules work straight away. To switch them on explicitly for a project and check that `.env` files are git-ignored, run:

```
/gatekeeper-lite:setup
```

Then, recommended:

```
/gatekeeper-lite:harden
```

## Credential-safety rules

What Claude treats as sensitive (all on by default):

| Category | Examples | Written as |
|---|---|---|
| `ips` | public IPv4 and IPv6 addresses | `{{SERVER_IP}}` |
| `private_ips` | 10.x, 172.16–31.x, 192.168.x | `{{PRIVATE_IP}}` |
| `rds` | `*.rds.amazonaws.com`, `*.mongodb.net`, Redis/ElastiCache, other database hosts | `{{RDS_ENDPOINT}}` |
| `endpoints` | the host in a URL, SSH targets, load balancers, hosts with a cloud region | `https://{{ENDPOINT}}/v1/orders` |
| `domains` | any other domain name, company email domains | `{{DOMAIN}}` |
| `aws_ids` | AWS account IDs in ARNs and ECR registries | `{{AWS_ACCOUNT_ID}}` |
| `secrets` | passwords, tokens, API keys, `Authorization: Bearer`, private keys, connection strings, S3 buckets | `{{DB_PASSWORD}}`, `{{S3_BUCKET}}` |

To keep false alarms down, these are never treated as secret: `localhost`, documentation addresses (`192.0.2.x`, `203.0.113.x`), public DNS resolvers, `example.com` and `*.test` hosts, well-known public sites, public mail providers like `gmail.com`, version numbers, and code that only refers to a value (`process.env.DB_HOST`).

Claude also tells you once when a real value has appeared in the conversation, and it suggests keeping it in an untracked `.env` file (rotating it if it's a password or key). It writes code that reads values from environment variables, and creates `.env.example` files with values like `YOUR_DB_HOST`.

**Important:** these are rules Claude follows, not a filter. Anything you type in a chat has already reached the model. Don't paste real credentials; put them in `.env` and give Claude the variable name.

### Un-gatekeep something

If a domain, endpoint or IP isn't secret:

- Tell Claude, for example "staging.yourapp.in isn't secret", and it adds it to `.gatekeeper/guard-allow.txt`. You can also edit that file yourself, one value per line. A domain covers its subdomains, and an IP range like `10.0.0.0/8` covers the IPs inside it.
- To stop treating a whole category as sensitive, tell Claude, for example "stop guarding domains". It sets `"protect": {"domains": false}` in `.gatekeeper/config.json`.

### Your organisation's own rules

Put a `gatekeeper.rules` file in the project root (or `~/.gatekeeper/rules.txt` for all your projects) to list what your organisation treats as secret, one rule per line:

```
rds: *.rds.amazonaws.com
redis: *.cache.amazonaws.com
alb: *.elb.amazonaws.com
ip: 10.20.0.0/16
aws_account: any
domain: yourcompany.internal
name: yourco-prod-*
text: Project-Falcon
```

Kinds: `domain`, `host`, `rds`, `redis`, `alb`, `endpoint`, `ip`, `aws_account`, `name`, `text`, `regex`. The file lists patterns, not secrets, and the same file works with the full Gatekeeper plugin.

### Turn the rules off or on, and check them

```
/gatekeeper-lite:status      ← on or off, and what's protected
/gatekeeper-lite:disable     ← credential rules off for this project
/gatekeeper-lite:enable      ← back on
```

### Stronger protection: `/gatekeeper-lite:harden`

The rules ask Claude not to open secret files. `/gatekeeper-lite:harden` makes Claude Code enforce it: it adds permission deny rules for `.env` files, keys and credential files to `.claude/settings.json` (or `.claude/settings.local.json` with `local`), after showing you what it will add. With `sandbox`, the operating system also blocks shell commands and scripts from reading them. Remove a rule from `permissions.deny` to undo it.

## What Gatekeeper Lite reads, stores and sends

- **Runs:** nothing. There are no hooks, scripts or MCP servers, only Markdown instructions for Claude.
- **Sends:** nothing. It makes no network requests and has no telemetry.
- **Stores:** your choices, in your project only: `.gatekeeper/config.json` (on/off and categories), `.gatekeeper/guard-allow.txt` (values you said aren't secret) and `.gatekeeper/guard-watch.txt` (domains always treated as secret). `/gatekeeper-lite:harden` adds deny rules to `.claude/settings.json` or `.claude/settings.local.json` after you confirm. Claude writes these files only when you run a command or ask it to; on ordinary tasks Gatekeeper Lite stays silent and creates nothing.
- **Reads:** those files and your organisation rules file (`gatekeeper.rules`, if you add one), and your project's files as part of normal work. The rules tell Claude not to open `.env` files or private keys unless you ask.

To remove it, uninstall the plugin, delete the project's `.gatekeeper/` folder, and remove any deny rules `harden` added.

## Full Gatekeeper for Claude Code

The full Gatekeeper plugin for Claude Code adds hooks that **block** messages, files and commands containing credentials before Claude sees them, a local vault that fills real values into commands on your computer and masks the output, and a status-line indicator. It's available from its GitHub repository, [loverobusta/claude-gatekeeper-plugin](https://github.com/loverobusta/claude-gatekeeper-plugin). It uses the same `.gatekeeper/` settings, so the two work together.

## License

MIT
