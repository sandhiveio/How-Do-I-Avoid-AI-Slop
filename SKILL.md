---
name: how-do-i-avoid-ai-slop
description: Design, build, or refine a distinctive interface when asked for UI without AI slop, generic AI styling, or «интерфейс без ИИ слопа». Research relevant product and visual references, adapt them to the project, and verify the rendered result.
---

# How Do I Avoid AI Slop?

1. Identify the user, their primary task, the screen's platform, and the real content it needs to support. Inspect the project's current UI, tokens, components, and conventions. For a redesign, exercise the existing flow and capture a baseline if it runs.
2. Use [the tool guide](references/tools.md) to inspect examples that solve the same design problem. Compare two relevant references when available. Extract specifics such as navigation depth, control placement, content density, typography, or state transitions. Apply those principles in an original composition that fits the product's brand and workflow.
3. Define the visual hierarchy around the primary task. Use realistic, project-appropriate content and select typography, spacing, color, and motion that make the hierarchy easier to use. Give decorative effects a specific job. Remove filler copy, ornamental labels, repeated headings, and cards that fragment related information. Keep existing tokens and primitives where they fit.
4. For implementation, build through the normal app entry point. Cover the states the flow actually uses, such as loading, empty, error, and success. Keep interaction labels explicit and support keyboard and touch input where applicable. Before importing third-party assets or code, check the specific item's terms, review the source, and confirm compatibility with the project.
5. Open the result using browser tooling or the project's visual preview. Inspect representative narrow and wide layouts for web UI, or target device sizes for native work. Complete the primary task and verify relevant states, focus visibility, contrast, overflow, and reduced-motion behavior where motion is present. Fix what you observe and check again. For design-only work, inspect frames and available prototype paths. Report the references that influenced the result and any checks you could not perform.
