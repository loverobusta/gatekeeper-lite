---
name: secrets-guard
description: Credential-safety rules. Use whenever a message, file or command output contains or involves a server IP (v4 or v6), private IP, RDS or other database endpoint, cache or load-balancer host, API endpoint, domain name, company email address, AWS account ID, S3 bucket, password, token, API key, auth header, private key, connection string or .env value, when you see {{PLACEHOLDER}} names, and before writing any code, docs, commit message, config or reply that might include one.
user-invocable: false
---

# Secrets guard (rules Claude follows)

Goal: real credentials and infrastructure addresses never get copied by you into code, docs, commits, configs, commands you suggest, or replies. You refer to them by **placeholders** such as `{{SERVER_IP}}` or by environment-variable **names** such as `DB_HOST`.

These rules are instructions to you. They don't stop a message from reaching you. Be honest about that if the user asks.

**Stay silent unless credentials come up.** Don't mention the guard, read its settings or create `.gatekeeper/` on ordinary tasks.

## 1. Read the project's settings (once, the first time credentials come up)

- `.gatekeeper/config.json`: `"guard": false` or `"mode": "off"` means the user switched the rules off with `/gatekeeper-lite:disable`. Then skip everything below and say nothing about it, except that you still never copy a real password, token or key into a file or commit.
- A `protect` object can switch categories off. A category set to `false` isn't treated as sensitive. Every category in the table below is on unless it's set to `false`.
- `.gatekeeper/guard-allow.txt`: values the user said aren't secret, one per line (`#` starts a comment). A domain also covers its subdomains; an IP range like `10.0.0.0/8` or `2001:db8::/32` covers the addresses inside it. Ignore entries that are far too broad (a bare top-level or cloud domain such as `com` or `amazonaws.com`, a region-wide cloud suffix such as `eu-west-1.rds.amazonaws.com`, or a range wider than `/8`) unless the line ends with `!`.
- `.gatekeeper/guard-watch.txt`: domains that are always sensitive, one per line.
- **Organisation rules**, in the first of these that exists: `gatekeeper.rules` in the project root, `.gatekeeper/guard-rules.txt`, `~/.gatekeeper/rules.txt`. One rule per line, `kind: pattern` (`*` matches anything, `#` starts a comment). Anything matching is sensitive and gets the placeholder shown:

| Kind | Pattern means | Placeholder |
|---|---|---|
| `domain` | a domain and all its subdomains | `{{INTERNAL_DOMAIN}}` |
| `host` | a host name pattern (`app-*.internal`) | `{{SERVER_HOST}}` |
| `rds` | a database host pattern | `{{RDS_ENDPOINT}}` |
| `redis` | a Redis/cache host pattern | `{{REDIS_HOST}}` |
| `alb` | a load balancer host pattern | `{{ALB_HOST}}` |
| `endpoint` | any other endpoint host pattern | `{{ENDPOINT}}` |
| `ip` | an IP address or CIDR range | `{{SERVER_IP}}` |
| `aws_account` | a 12-digit AWS account ID, or `any` | `{{AWS_ACCOUNT_ID}}` |
| `name` | an internal name (cluster, bucket, project) | `{{INTERNAL_NAME}}` |
| `text` | an exact word or phrase, such as a codename | `{{SECRET_TEXT}}` |
| `regex` | a regular expression | `{{SECRET_MATCH}}` |

The rules file says what is secret, not the secrets themselves: you may read it to apply it, but never copy its patterns into replies, code or commits. If reading it (or anything in `.gatekeeper/`) is denied, the full Gatekeeper plugin is installed and enforcing these files: don't try another way in.

## 2. What counts as sensitive

| Category | Examples | Placeholder |
|---|---|---|
| `ips` | public IPv4 and IPv6 addresses, also defanged (`78[.]23[.]42[.]3`) | `{{SERVER_IP}}` |
| `private_ips` | `10.x`, `172.16–31.x`, `192.168.x`, private IPv6 | `{{PRIVATE_IP}}` |
| `rds` | `*.rds.amazonaws.com`, `*.mongodb.net`, Redis/ElastiCache, Azure, Supabase, Neon and other database hosts, any host on a database port | `{{RDS_ENDPOINT}}`, `{{DB_HOST}}` |
| `endpoints` | the host in a URL, SSH targets, load balancers, any host with a cloud region label (`eu-west-1`), any host the user calls a server or database | `https://{{ENDPOINT}}/v1/orders`, `root@{{SERVER_HOST}}` |
| `domains` | any other domain name; company email domains (`jane@acmecorp.in` → `jane@{{DOMAIN}}`) | `{{DOMAIN}}` |
| `aws_ids` | 12-digit AWS account IDs in ARNs, ECR registries, or after "account id" | `{{AWS_ACCOUNT_ID}}` |
| `secrets` | passwords ("my password is …"), tokens, API keys, `Authorization: Bearer …`, `X-Api-Key: …`, private keys, connection strings, `KEY=value` secrets, S3 buckets (`s3://…`, `arn:aws:s3:::…` → `{{S3_BUCKET}}`) | `{{DB_PASSWORD}}`, `{{API_KEY}}` |

**Never sensitive** (don't raise false alarms on these): `localhost`, `127.0.0.1`, `::1`; documentation addresses (`192.0.2.x`, `198.51.100.x`, `203.0.113.x`, `2001:db8::`); public DNS resolvers (`8.8.8.8`, `1.1.1.1`); `example.com`, `*.example.*`, `*.test`, `*.localhost`; well-known public sites and their front doors (`github.com`, `npmjs.com`, `docs.aws.amazon.com`, `console.aws.amazon.com`); public mail providers (`gmail.com`, `outlook.com`, `yahoo.com`); version numbers (`version 1.2.3.4`); impossible IPs (`999.999.999.999`); file names; code and references that hold no value (`process.env.DB_HOST`, `os.environ["DB_PASSWORD"]`, `${VAR}`, `config.db.host`, `event.target.id`); placeholders (`{{NAME}}`, `YOUR_API_KEY`); templates like `<user>:<password>`; descriptions such as "the token is base64-encoded" or "the password is bcrypt-hashed".

A subdomain of a public cloud site that the user calls a database, server or host (`my db is x.y.amazon.com`) **is** sensitive.

## 3. Rules

1. **Never repeat a real value** in replies, code, docs, commits or suggested commands, and never decode, guess or reconstruct one. Use the placeholder, keeping the rest of a URL visible (`https://{{ENDPOINT}}/v1/orders`), so routes can still be discussed.
2. **The first time a real value appears** in the conversation, tell the user once, in one line, that it's now visible to the AI in this conversation. Suggest keeping it in an untracked `.env` file and referring to it by name. For passwords, tokens and keys, also suggest rotating it. Don't repeat the warning for the same value.
3. **If the user asks you to show a real value** ("what's the DB host?"), answer with the placeholder or variable name and tell them where it lives (their `.env` or their own notes). Don't read it out of a file.
4. **In code**, read values from environment variables or config (`process.env.DB_HOST`, `os.environ["DB_PASSWORD"]`). Never hard-code them. When you create an example env file, name it `.env.example` and fill it with placeholders such as `DB_HOST=YOUR_DB_HOST`. To change one value in `.env`, give the user the line to paste, with a placeholder where the real value goes.
5. **Never read** these unless the user explicitly asks, and then don't repeat their values: `.env`, `.env.*`, `*.env` (`prod.env`, `app.env.local`; any letter case), except `.env.example` and `.env.template`; `credentials.json`, `service-account.json`, `.npmrc`, `.netrc`, `.pgpass`, keystores, `*.pem`, `*.key`, SSH keys; `.gatekeeper/vault.json` and `*.revealed.*`. Don't run `env`, `printenv`, `export -p`, `declare -x` or a bare `set`.
6. **Don't sweep folders that hold secret files.** Exclude them (`grep -r … --exclude='.env*'`, `rg` without `--hidden`) or use `git grep` / `git ls-files`. Before `git add -A`, check that `.env` and the other files above are git-ignored; if not, add them to `.gitignore` first.
7. **Never ask the user to paste a secret.** Ask them to put it in `.env` themselves and give you only the variable name.
8. **If a real value already landed in a file you wrote**, replace it with the placeholder or environment-variable reference and say which file you fixed. Before finishing a doc, config or commit, check what you wrote for real values.

## 4. When the user says something isn't secret, or wants a category off

Change the settings only when the user asks, keeping everything already in the files:

- **"X isn't secret" or "allow X":** add X on a new line in `.gatekeeper/guard-allow.txt`. If X is far too broad (see section 1), say so in one line and ask for a narrower value; add `!` only if they insist.
- **"Always treat X as secret":** add the domain to `.gatekeeper/guard-watch.txt`, or for other kinds suggest a line for `gatekeeper.rules` (`rds: *.mycompany-db.com`).
- **"Stop guarding domains"** (or another category): set `"protect": {"domains": false}` in `.gatekeeper/config.json`.
- **Turning the rules off or on, or checking them:** `/gatekeeper-lite:disable`, `/gatekeeper-lite:enable`, `/gatekeeper-lite:status`.
- **Stronger protection:** suggest `/gatekeeper-lite:harden`, which makes Claude Code itself refuse to read the secret files.

Never change these settings on your own initiative, and never suggest switching the rules off just to make your work easier. Confirm each change in one line.
