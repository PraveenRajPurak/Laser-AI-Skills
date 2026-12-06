# Laser AI Skills

Laser AI Skills is a collection of reusable AI agent skills for laser fabrication, affiliated with **Designing Galaxy**. The first skill grew out of a series of design and fabrication tests with Codex. The goal is to turn those tested workflows into skills that other people can install and reuse.

## Image to Laser Cut

[Image to Laser Cut](image-to-laser-cut/SKILL.md) helps people turn a product photo, sketch, or approved AI-generated mockup into fabrication files without drawing every part manually in CAD. The skill is registered as `build-cut-and-print` and appears as **Build Cut and Print Files** in Codex.

The agent reviews the reference and resolves fabrication questions about layers, materials, dimensions, and alignment before drawing the affected geometry. A single full-size master keeps matching edges and print artwork aligned across the exported parts.

Depending on the job, the skill delivers:

- Dimensioned cut SVGs for each distinct physical profile.
- Separate editable print SVGs and full-size transparent PNGs for printed faces.
- An assembly proof for checking layer placement and alignment.

A photograph can guide the shape and appearance. Provide a known dimension for scale and any measurements required for physical fit. For exact print reproduction, provide the original artwork, fonts, or QR destinations when available.

### Install and use

1. Install the [skill folder](image-to-laser-cut/) using your agent’s local skill installation method. Keep `SKILL.md`, `agents/`, and `assets/` together.
2. In Codex, invoke `$build-cut-and-print`. In another agent that accepts skill instructions, refer to the skill by its registered name or provide [SKILL.md](image-to-laser-cut/SKILL.md) directly.
3. Attach your reference image and include any known dimensions and assembly notes. Answer the agent’s remaining fabrication questions, then review the proof and dimensions before cutting or printing.

### Model testing

The maintainer reports testing on GPT-6.2 Astra Light, GPT-6.2 Astra Medium, and Gemini Neon. Compatibility with additional models remains to be tested.

## Maintaining the collection

Keep each skill in its own top-level folder with its own `SKILL.md` and any required assets. Track changes to each skill in Git as new laser fabrication workflows are tested.

Before publishing changes, review staged files for customer images, generated artwork, job details, local paths, and secrets. Keep private test inputs and generated files under one of the ignored local folders. On GitHub, set a public-safe Git author name and your account’s GitHub-provided no-reply email before the first commit. Inspect both author and committer details before pushing.
