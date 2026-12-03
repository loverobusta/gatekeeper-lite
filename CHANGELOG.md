# Changelog

## 2.0.0 (2026-12-03)

- **Model routing removed**, to match full Gatekeeper. Gatekeeper Lite is now credential-safety rules only. The `model-routing` skill and the `researcher`, `builder` and `quick` agents are gone; a `models` entry left in `.gatekeeper/config.json` is ignored.
- `/gatekeeper-lite:setup` now switches the rules on for the project and makes sure `.env` files are git-ignored, instead of asking about models.
- `/gatekeeper-lite:status` and `/gatekeeper-lite:disable` no longer mention models.

## 1.1.0 (2026-12-03)

Brings the rules from full Gatekeeper 2.4 into Lite.

- **New categories:** IPv6 and defanged IPs, AWS account IDs (`{{AWS_ACCOUNT_ID}}`), S3 buckets (`{{S3_BUCKET}}`), company email domains, `Authorization: Bearer` and `X-Api-Key` headers, Redis/ElastiCache and load-balancer hosts, hosts with a cloud region label.
- **Organisation rules file:** `gatekeeper.rules` (or `.gatekeeper/guard-rules.txt`, `~/.gatekeeper/rules.txt`) with `domain`, `host`, `rds`, `redis`, `alb`, `endpoint`, `ip`, `aws_account`, `name`, `text` and `regex` rules. Same format as full Gatekeeper. Watch list `.gatekeeper/guard-watch.txt`.
- **Fewer false alarms:** documentation IPs, public DNS resolvers, example and `.test` hosts, public mail providers, version numbers and code references such as `process.env.DB_HOST` are never flagged.
- **More protected files:** `*.env` in any case, `credentials.json`, `service-account.json`, `.npmrc`, `.netrc`, `.pgpass`, keystores; no folder-wide sweeps over secret files; `.gitignore` checked before `git add -A`.
- **Too-broad allow entries** (`com`, `amazonaws.com`, ranges wider than /8) are ignored unless they end with `!`.
- **Asking for a real value** gets the placeholder back, never the value.
- **Silent** unless credentials come up.
- **New `/gatekeeper-lite:status`:** on or off, categories, models.
- **New `/gatekeeper-lite:harden`:** adds Claude Code permission deny rules (and optionally the sandbox) for secret files, after you confirm.

## 1.0.0 (2026-12-02)

- First release: model routing (Opus research, Sonnet build, Haiku quick) and credential-safety rules.
