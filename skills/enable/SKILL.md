---
name: enable
description: Turn the Gatekeeper Lite credential rules back on for this project. Run as /gatekeeper-lite:enable.
disable-model-invocation: true
---

The user ran `/gatekeeper-lite:enable` to switch the credential rules back on for this project.

1. Read `.gatekeeper/config.json` in the project root, or start from `{}` if it doesn't exist.
2. Set `mode` to the value in `mode_before_off` if there is one, otherwise to `"ask"`. Set `"guard": true`. Keep every other key and write the file back.
3. Reply in two short lines:
   - "Gatekeeper Lite's credential rules are **on** for this project."
   - Name the protected categories that are on, in a few words (IPs, private IPs, database endpoints, endpoints, domains, AWS IDs, secrets), leaving out any that `protect` sets to `false`.
