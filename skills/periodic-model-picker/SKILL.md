---
name: periodic-model-picker
description: Opens the interactive 118-element Model Periodic Table sidecar panel in Antigravity to select Gemini element models (Hydrogen, Helium, Carbon, Neon, Argon + Thinking levels) or switch swarm models. Use when the user asks to open the periodic table model selector, choose an element model, or runs /periodic-model-picker.
---

# Model Periodic Table Selector

Use this skill when the user wants to browse or pick models via the **Gemini Model Periodic Table** (`1 H` Hydrogen, `2 He` Helium, `6 C` Carbon, `10 Ne` Neon, `18 Ar` Argon, plus all 118 elements and thinking levels).

## 1. Open the Interactive Periodic Table Panel

Always include the clickable sidecar pill in your response so the user can open the interactive Periodic Table in Antigravity's side pane with one click:

```markdown
[Model Periodic Table](sidecar://periodic-model-picker/periodic-table/)
```

## 2. Gemini Element Model Reference

| Element | Atomic # | Model Name | Specialty | Antigravity Model IDs |
| :--- | :--- | :--- | :--- | :--- |
| **H** | 1 | **Gemini 4 Hydrogen** | Everyday help | `gemini-4-hydrogen-low`, `gemini-4-hydrogen-medium`, `gemini-4-hydrogen-high`, `gemini-4-hydrogen-xhigh` |
| **He** | 2 | **Gemini Helium** | Fast & efficient workhorse | `gemini-helium-low`, `gemini-helium-medium`, `gemini-helium-high`, `gemini-helium-xhigh` |
| **C** | 6 | **Gemini 4 Carbon** | Most complex work | `gemini-4-carbon-low`, `gemini-4-carbon-medium`, `gemini-4-carbon-high` |
| **Ne** | 10 | **Gemini 4 Neon** | Fast deep reasoning | `gemini-4-neon-low`, `gemini-4-neon-medium`, `gemini-4-neon-high`, `gemini-4-neon-xhigh` |
| **Ar** | 18 | **Gemini 4 Argon** | Code and analysis | `gemini-4-argon-low`, `gemini-4-argon-medium`, `gemini-4-argon-high` |

Also available in the footer bar: `Orchestrator (Neon)` (`gemini-pro-orchestrator-neon`), `Orchestrator (Carbon)` (`gemini-pro-orchestrator`), `Claude Sonnet 5.5`, and `Claude Opus 5.5`.

## 3. Switching Models in Swarm Sessions

If the user asks to switch your current model or a swarm worker's model to a chosen element (e.g., "Switch to Helium High", "Switch to Neon High", or "Use Hydrogen Medium"), call the `swarm` tool with `action: "model"` and the mapped model ID (for example `model: "gemini-helium-high"`). For regular single-agent conversations, remind the user they can launch a new chat directly from the [Model Periodic Table](sidecar://periodic-model-picker/periodic-table/) pane or pick the element in **Settings → Model Selection**.
