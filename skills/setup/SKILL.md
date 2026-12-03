---
name: setup
description: Set up Gatekeeper Lite in this project and choose which models handle research, building and quick questions. Run as /gatekeeper-lite:setup after installing, or any time to change the models.
disable-model-invocation: true
---

# /gatekeeper-lite:setup

The user just ran the setup command. **Don't write any text before the questions:** they are the first thing the user sees.

## 1. Read the saved settings

Read `.gatekeeper/config.json` in the project root if it exists. It may hold a `models` object from an earlier setup, and other Gatekeeper settings that you must keep.

## 2. Ask the model-routing questions immediately

Make **one** `AskUserQuestion` call with these four questions. Use exactly these headers. Put the recommended option first, with "(recommended)" in its label. If a choice is already saved, add " (current)" to that option's label.

| Header | Question | Options |
|---|---|---|
| `Research` | Which model should handle research and heavy tasks (comparing options, architecture, hard bugs, long docs)? | Opus (recommended) · Sonnet |
| `Build` | Which model should do the building (writing code, running commands and tests)? | Sonnet (recommended) · Opus · Haiku |
| `Quick Qs` | Which model should answer quick questions? | Haiku (recommended) · Sonnet |
| `Mode` | How should routing work? | Auto (recommended): hand each task to a helper on the chosen model · Suggest only: stay in this session and suggest model switches · Off |

Without the picker, ask the same four questions as a short numbered list. If the user skips or says "default", use the recommended answers.

## 3. Save

Write `.gatekeeper/config.json`, creating the `.gatekeeper/` folder if needed. **Keep every key already in the file** and set only `models`:

```json
{
  "models": { "research": "opus", "execute": "sonnet", "quick": "haiku", "mode": "auto" }
}
```

Use lowercase values. `mode` is `auto`, `suggest` or `off`.

## 4. Confirm in four short lines

```
Gatekeeper Lite is on for this project.
Models: research <X> · build <Y> · quick <Z> (<mode>). Run /gatekeeper-lite:setup again to change.
Credentials: I'll keep IPs, database endpoints, domains, AWS IDs and keys out of everything I write and use placeholders like {{SERVER_IP}} instead.
Check it any time with /gatekeeper-lite:status · Recommended: /gatekeeper-lite:harden so Claude Code itself can't read your .env and key files.
```

Then stop and wait for the user's next request.
