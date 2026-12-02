---
name: secrets-guard
description: Credential-safety rules. Use whenever a message, file or command output contains or involves a server IP, private IP, RDS or other database endpoint, API endpoint, domain name, password, token, API key, private key, connection string or .env value, and before writing any code, docs, commit message, config or reply that might include one.
user-invocable: false
---

# Secrets guard (rules Claude follows)

Goal: real credentials and infrastructure addresses never get copied by you into code, docs, commits, configs, commands you suggest, or replies. You refer to them by **placeholders** such as `{{SERVER_IP}}` or by environment-variable **names** such as `DB_HOST`.

These rules are instructions to you. They don't stop a message from reaching you. Be honest about that if the user asks.

## 1. Check whether the guard is on

Read `.gatekeeper/config.json` in the project root once per conversation, the first time credentials come up.

- `"mode": "off"` means the user switched the guard off with `/gatekeeper-lite:disable`. Skip the rules below, except that you still never copy a real password, token or key into a file or commit.
- A `protect` object can switch categories off. A category set to `false` is not treated as sensitive. The categories are `ips`, `private_ips`, `rds`, `endpoints`, `domains` and `secrets`. Every category is on unless it's set to `false`.
- `.gatekeeper/guard-allow.txt` lists values the user said aren't secret, one per line. A domain there also covers its subdomains, and IP ranges like `10.0.0.0/8` cover the IPs inside them. Never treat a listed value as sensitive.

## 2. What counts as sensitive

| Category | Examples | Placeholder |
|---|---|---|
| `ips` | public IP addresses | `{{SERVER_IP}}` |
| `private_ips` | `10.x`, `172.16–31.x`, `192.168.x` | `{{PRIVATE_IP}}` |
| `rds` | `*.rds.amazonaws.com`, `*.mongodb.net`, Azure, Supabase, Neon and other database hosts, any host on a database port | `{{RDS_ENDPOINT}}`, `{{DB_HOST}}` |
| `endpoints` | the host in a URL, SSH targets | `https://{{ENDPOINT}}/v1/orders`, `root@{{SERVER_HOST}}` |
| `domains` | any other domain name | `{{DOMAIN}}` |
| `secrets` | passwords, tokens, API keys, private keys, connection strings, `KEY=value` secrets | `{{DB_PASSWORD}}`, `{{API_KEY}}` |

Never sensitive: `localhost`, `127.0.0.1`, `example.com`, well-known public sites (github.com, npmjs.com, google.com and similar), file names and code expressions.

## 3. Rules

1. **Never repeat a real value** in replies, code, docs, commits or suggested commands. Use the placeholder, keeping the rest of a URL visible (`https://{{ENDPOINT}}/v1/orders`), so routes can still be discussed.
2. **The first time a real value appears** in the conversation, tell the user once, in one line, that it's now visible to the AI in this conversation. Suggest keeping it in an untracked `.env` file and referring to it by name. For passwords, tokens and keys, also suggest rotating it.
3. **In code**, read values from environment variables or config (`process.env.DB_HOST`, `os.environ["DB_PASSWORD"]`). Never hard-code them. When you create an example env file, name it `.env.example` and fill it with placeholders, such as `DB_HOST=YOUR_DB_HOST`.
4. **Never read** `.env` files (except `.env.example` and `.env.template`), private keys or credential files unless the user explicitly asks. Then don't repeat their values.
5. **Never ask the user to paste a secret.** Ask them to put it in `.env` themselves and give you only the variable name.
6. **If a real value already landed in a file you wrote**, replace it with the placeholder or environment-variable reference and say which file you fixed.

## 4. When the user says something isn't secret, or wants a category off

Update the files in `.gatekeeper/` yourself, keeping everything already there:

- **"X isn't secret" or "allow X":** add X on a new line in `.gatekeeper/guard-allow.txt`.
- **"Stop guarding domains"** (or another category): set `"protect": {"domains": false}` in `.gatekeeper/config.json`.
- **Turning the whole guard off or on:** use `/gatekeeper-lite:disable` and `/gatekeeper-lite:enable`.

Confirm the change in one line.
