---
name: status
description: Show whether Gatekeeper Lite's credential rules are on or off for this project, and the model routing. Run as /gatekeeper-lite:status.
disable-model-invocation: true
---

The user ran `/gatekeeper-lite:status`.

1. Read `.gatekeeper/config.json` in the project root. If it doesn't exist, the rules are on with default settings and model routing is off.
2. Check, without printing their contents: how many non-comment lines `.gatekeeper/guard-allow.txt` has, whether an organisation rules file exists (`gatekeeper.rules`, `.gatekeeper/guard-rules.txt` or `~/.gatekeeper/rules.txt`), and whether `.claude/settings.json` or `.claude/settings.local.json` has a deny rule containing `.env`.
3. Reply in three or four short lines, nothing else:
   - First line, exactly one of: "🔒 **Gatekeeper Lite is ON** for this project." or "🔓 **Gatekeeper Lite is OFF** for this project. Turn it on with /gatekeeper-lite:enable."
   - The protected categories that are on, in a few words (IPs, private IPs, database endpoints, endpoints, domains, AWS IDs, secrets), leaving out any `protect` sets to `false`. Add how many values the allow list lets through (a number only) and "organisation rules: yes" if a rules file exists.
   - Models: "research <X> · build <Y> · quick <Z> (<mode>)", or "Model routing is off. Run /gatekeeper-lite:setup to choose models."
   - If no deny rule was found: "For Claude Code-level protection of secret files, run /gatekeeper-lite:harden."
