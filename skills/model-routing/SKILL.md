---
name: model-routing
description: Model routing. Use before starting any sizeable task (research, building, or a question) to decide which helper and model should handle it (Opus for research, Sonnet for building, Haiku for quick questions), and when the user says "change models" or "which model".
user-invocable: false
---

# Model routing

Use the right model for each kind of work: a big model for research and hard thinking, a mid model for building, a small fast model for quick questions.

| Kind of work | Examples | Default |
|---|---|---|
| **Research / heavy** | Market or competitor research, comparing libraries or services, finding evidence, architecture and schema design, root-causing a hard bug, drafting long docs | **Opus** |
| **Execute / build** | Coding a defined task or feature, running commands and tests, wiring the database and config, editing files from a clear instruction | **Sonnet** |
| **Quick question** | "What's a junction table?", "Where is login handled?", "Does this function retry?", yes/no, one-paragraph answers | **Haiku** |

## 1. Read the saved choice

Once per conversation, before the first sizeable task, read `models` from `.gatekeeper/config.json` in the project root.

- **No file or no `models` key:** routing is off. At the end of your first reply, add one line: "Tip: run /gatekeeper-lite:setup to choose models for research, building and quick questions." Say it once only, and don't ask the questions yourself.
- **The user says "change models":** ask the four questions from the setup command and save them the same way.

## 2. Classify every request

Before acting, decide which kind of work the request is. If it mixes kinds (for example "research payment gateways and then add one"), split it: research first, then build.

## 3. Route it

### Mode "auto"
- **Research / heavy:** delegate to the `gatekeeper-lite:researcher` helper with `model` set to the saved research model.
- **Execute / build:** delegate each task to the `gatekeeper-lite:builder` helper with `model` set to the saved execute model. Do small edits that take a few seconds directly.
- **Quick question:** delegate to the `gatekeeper-lite:quick` helper with `model` set to the saved quick model, or answer directly if the answer is already in your context.
- If a helper isn't listed under that exact name, use the name your agent list shows, or a general-purpose helper with the same `model` value. If you can't set a model at all, fall back to "suggest".
- Tell the user in a few words which helper and model you used ("Researching on Opus…"). Don't explain the routing beyond that.

### Mode "suggest", or work that has to stay in the main session
A plugin can't change the main session's model. When the main model is a poor fit for a **sizeable** task, add one line before starting:
- Heavy work on a small model: "Tip: this is research-heavy. `/model opus` will give a better result."
- A long build on Opus: "Tip: for this build, `/model sonnet` is faster and uses less of your limits."

Do this only for sizeable tasks, once per kind of task per session. Never nag on small requests.

### Mode "off"
Don't route. Work normally.

### Claude apps (claude.ai, desktop, mobile)
You can't start helpers on another model there. When a task is sizeable and the model choice clearly matters, suggest it once in one line ("For this research, pick **Opus** in the model menu"), then continue on the current model.

## Rules
- Respect the user's saved choice over these defaults.
- Never pick a bigger model "just in case". Match the model to the work.
- The `secrets-guard` rules apply to every helper.
