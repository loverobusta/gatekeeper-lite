---
name: disable
description: Turn the Gatekeeper Lite credential rules off for this project. Run as /gatekeeper-lite:disable.
disable-model-invocation: true
---

The user ran `/gatekeeper-lite:disable` to switch the credential rules off for this project.

1. Read `.gatekeeper/config.json` in the project root, or start from `{}` if it doesn't exist.
2. If `mode` is set to something other than `off`, copy its value into `mode_before_off`. Then set `"mode": "off"` and `"guard": false`. Keep every other key, including `models`, and write the file back. Create the `.gatekeeper/` folder if needed.
3. Reply in two short lines, with nothing else:
   - "Gatekeeper Lite's credential rules are **off** for this project."
   - "Turn them back on any time with `/gatekeeper-lite:enable`. Model routing is unchanged."

While the rules are off, still never copy a real password, token or key into code, docs or commits.
