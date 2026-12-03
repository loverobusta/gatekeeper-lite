---
name: harden
description: Add Claude Code permission deny rules so Claude Code itself refuses to read .env files, keys and other secret files in this project. Run as /gatekeeper-lite:harden (add "local" to keep the rules out of git, "sandbox" to also block them for shell commands).
disable-model-invocation: true
---

# /gatekeeper-lite:harden

The user ran this command to make Claude Code enforce what the credential rules ask: these files can't be read, even by mistake. Claude Code enforces deny rules for its Read, Edit and Grep tools; with the sandbox on, the operating system also blocks shell commands and scripts from reading them.

1. **Pick the file.** If the user's arguments include `local`, use `.claude/settings.local.json` (just for them, not committed). Otherwise use `.claude/settings.json` (shared with the team through git).
2. **Find the secret files** in the project with `git ls-files --others --cached --exclude-standard` plus a listing of ignored files (`git status --ignored --porcelain`), or `ls -a` outside git. Match names only, never open them: `.env`, `.env.*`, `*.env` (any case), except `.env.example` and `.env.template`; `credentials.json`, `service-account.json`, `.npmrc`, `.netrc`, `.pgpass`, `*.pem`, `*.key`, keystores.
3. **Build the deny list:**
   - `Read(/<path>)` for each file found, plus these, always: `Read(/.env)`, `Read(/.env.local)`, `Read(/.env.development)`, `Read(/.env.development.local)`, `Read(/.env.production)`, `Read(/.env.production.local)`, `Read(/.env.staging)`, `Read(/.env.test)`, `Read(/.env.test.local)`
   - `Read(/**/.env)`, `Read(/**/*.env)`, `Read(/**/*.revealed.*)`, `Read(/**/*.pem)`, `Read(/**/*.key)`, `Read(/.gatekeeper/vault.json)`
4. **Show the user** in two or three lines which file you'll change and how many rules you'll add (list the file names found, not their contents). Say that Claude won't be able to read those files afterwards even if asked, and that they can remove a rule from `permissions.deny` to undo it. Ask "Add them?" and wait for a yes.
5. **Write.** Read the settings file if it exists (if it isn't valid JSON, stop and tell the user to fix it first). Keep every existing key. Add only the rules not already in `permissions.deny`. If the arguments include `sandbox`, also set `sandbox.enabled` to `true` and add `./<path>` for each secret file that exists to `sandbox.filesystem.denyRead`. Create `.claude/` if needed.
6. **Confirm in two lines:** how many rules were added to which file, and "Restart Claude Code (or start a new session) for them to take effect."
