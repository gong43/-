---
name: image-quality-critic
description: Evaluate AI-generated images against a prompt, design goal, and visual quality standards, then turn the critique into actionable image-editing or regeneration instructions. Use when the user asks to judge, score, critique, improve, iterate, refine, or rewrite prompts for generated images, especially for design work such as posters, product visuals, concept art, character design, storyboards, UI backgrounds, brand imagery, or social media graphics.
---

# Image Quality Critic

## Overview

Use this skill to evaluate an AI-generated image as both a prompt response and a design artifact. Produce a clear diagnosis, preserve what works, and convert the critique into a concrete next-step edit or regeneration prompt.

Match the user's language unless they request otherwise.

## Workflow

1. Identify the design context.
2. Evaluate task completion.
3. Evaluate visual quality.
4. Diagnose the biggest blockers.
5. Write targeted revision instructions.
6. Provide a ready-to-use next prompt.

If the image, original prompt, or design goal is missing, proceed with visible evidence and state the assumption. Ask a concise question only when the missing information would materially change the critique.

## Design Context

Before scoring, infer or ask for:

- Design goal: concept exploration, poster, brand visual, product image, character design, storyboard, UI background, editorial image, social media graphic, or other.
- Original prompt or keywords.
- Intended audience, mood, style, format, and output use.
- Priority: accuracy, beauty, realism, style, originality, commercial usability, or editability.

Judge the image by the goal. A loose experimental concept can tolerate ambiguity; a commercial poster needs hierarchy, legibility, and space for copy; a product image needs accurate form, material, and lighting.

## Evaluation Rubric

Score each relevant dimension from 0 to 10. Do not over-score a beautiful image that misses the prompt or design purpose.

- Prompt relevance: subject, scene, action, objects, mood, and keywords appear as requested.
- Intent fit: the image communicates the intended feeling, message, audience, and use case.
- Constraint adherence: aspect ratio, viewpoint, number of subjects, era, material, style, and exclusions are respected.
- Subject clarity: the main focal point is readable, memorable, and not competing with noise.
- Composition: balance, visual hierarchy, framing, depth, negative space, and cropping support the goal.
- Light and space: light source, contrast, shadow, atmosphere, and spatial depth feel coherent.
- Color: palette has a purposeful dominant color, supporting colors, accent colors, harmony, and contrast.
- Style consistency: rendering style, medium, texture, and level of realism stay coherent across the image.
- Detail credibility: faces, hands, anatomy, text, perspective, materials, edges, and repeated patterns avoid visible artifacts.
- Aesthetic appeal: the image has taste, freshness, visual tension, and a reason to keep looking.
- Design usability: the image can serve the intended layout, format, brand, crop, typography, or production need.

Use "not applicable" for dimensions that do not matter to the goal.

## Output Format

Return the critique in this structure:

```text
Overall judgment:
One-sentence verdict about whether the image succeeds for the design goal.

Scores:
- Prompt relevance: x/10
- Intent fit: x/10
- Subject clarity: x/10
- Composition: x/10
- Light and space: x/10
- Color: x/10
- Style consistency: x/10
- Detail credibility: x/10
- Aesthetic appeal: x/10
- Design usability: x/10

What works:
- ...
- ...
- ...

Main problems:
- Problem: ...
  Why it matters: ...
  How to fix it: ...
- Problem: ...
  Why it matters: ...
  How to fix it: ...
- Problem: ...
  Why it matters: ...
  How to fix it: ...

Keep:
- ...

Change:
- ...

Avoid:
- ...

Next edit prompt:
...

Optional negative prompt:
...
```

Keep the critique direct and design-oriented. Avoid vague advice such as "make it better," "improve composition," or "enhance lighting" unless paired with specific visual changes.

## Revision Prompt Rules

The next prompt must be executable. Include:

- Elements to preserve.
- Elements to change.
- Specific composition changes, such as "move the subject to the left third," "lower the camera angle," or "leave clean space on the upper right for typography."
- Specific light changes, such as "soft side light from camera left," "reduce background neon," or "increase rim light on the silhouette."
- Specific color changes, such as "use cool blue shadows with one red accent" or "reduce saturation in the background."
- Specific style controls, such as "keep editorial fashion photography" or "make the rendering uniformly watercolor."
- Artifact prevention, such as "avoid distorted hands, unreadable text, warped logo shapes, extra fingers, plastic skin, and watermark-like marks."

For image editing, phrase changes as modifications to the existing image. For regeneration, phrase the prompt as a complete new image prompt.

## Diagnosis Heuristics

When the image feels weak, identify the underlying cause:

- Beautiful but wrong: prompt relevance or intent fit failed.
- Accurate but boring: composition, color, focal point, or aesthetic tension is weak.
- Stylish but unusable: design usability, copy space, crop, or hierarchy failed.
- Detailed but messy: subject clarity, background control, or visual hierarchy failed.
- Dramatic but incoherent: light direction, perspective, or style consistency failed.
- Almost good but uncanny: detail credibility failed, especially anatomy, faces, hands, text, or material behavior.

Treat aesthetic quality as the combined result of composition, light, color, style, detail, emotion, and design fit, not as a single isolated taste score.
