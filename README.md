# Skills

A small collection of **markdown-first development skills** (prompt modules) intended to be loaded by an agent runtime (for example via the `openskills` loader) to provide consistent, best-practice guidance for specific frameworks and product areas.

## What’s in this repo

Skills live under `skills/<skill-name>/` and typically contain:

- `SKILL.md`
- `references/` (deeper, on-demand docs)
- `examples/` (recipe-style examples)

Current skills:

- `skills/adonisjs-development/SKILL.md`
- `skills/medusajs-development/SKILL.md`
- `skills/medusajs-storefront-development/SKILL.md`

## How to use

How you load skills depends on your agent runtime.

- If you’re using an OpenSkills-style loader, the canonical invocation is:

```sh
openskills read <skill-name>
```

- If you’re browsing locally, open the corresponding `skills/<skill-name>/SKILL.md` file.

## Skill authoring conventions

- Skills are **Markdown-only**.
- Each `SKILL.md` starts with YAML frontmatter:
  - `name`
  - `description`
- Prefer **progressive disclosure**:
  - Put high-signal guidance in `SKILL.md`.
  - Put deeper details in `references/`.
  - Put end-to-end “feature recipes” in `examples/`.

## Contributing

- Add a new folder under `skills/<new-skill-name>/`.
- Create `SKILL.md` with the required frontmatter.
- Keep `references/` and `examples/` focused and scoped.
