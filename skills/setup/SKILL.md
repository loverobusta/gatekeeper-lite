---
name: setup
description: Set up Gatekeeper Lite's credential rules in this project. Run as /gatekeeper-lite:setup after installing.
disable-model-invocation: true
---

# /gatekeeper-lite:setup

The user ran the setup command to switch on the credential rules in this project.

1. Read `.gatekeeper/config.json` in the project root if it exists, and keep every key already in it. Set `"guard": true` and, if `mode` is missing or `"off"`, set `"mode": "on"`. Create the `.gatekeeper/` folder if needed and write the file back.
2. Check, without opening them, whether `.env` files or keys exist in the project and whether `.gitignore` covers them. If one isn't git-ignored, add it to `.gitignore` and say so.
3. Reply in four short lines, with nothing else:

```
Gatekeeper Lite is on for this project.
I'll keep IPs, database endpoints, domains, AWS IDs and keys out of everything I write and use placeholders like {{SERVER_IP}} instead.
Keep real values in .env and give me only the variable name · Your organisation's own rules can go in gatekeeper.rules
Check with /gatekeeper-lite:status · Recommended: /gatekeeper-lite:harden so Claude Code itself can't read your .env and key files.
```
