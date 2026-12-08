# Fashion Design Skill

A reusable AI skill for fashion design and apparel development.

## Contents
- `SKILL.md`: main skill instructions and activation description.
- `references/`: design workflow, textiles, technical design, and image prompt guidance.
- `templates/`: reusable tech-pack and collection-planning templates.

## Install in a GitHub repository
1. Create or open the repository where you keep your agent skills.
2. Add a folder named `fashion-design`.
3. Upload the contents of this folder, preserving the directory structure.
4. Commit and push the changes.

Expected structure:

```text
fashion-design/
├── SKILL.md
├── README.md
├── references/
│   ├── fashion-design-workflow.md
│   ├── textiles-and-materials.md
│   ├── technical-design-guide.md
│   └── prompt-library.md
└── templates/
    ├── tech-pack-template.md
    └── collection-planner.md
```

## Use with Claude Code / compatible agent skill loaders
Place the `fashion-design` folder in a skills directory recognized by your agent, for example:
- Project-level: `.claude/skills/fashion-design/`
- User-level Claude Code: `~/.claude/skills/fashion-design/`

The exact discovery path depends on the agent and its version. The `SKILL.md` file is the entry point.

## Use through GitHub
GitHub stores and versions the skill files; it does not automatically install a skill into every AI assistant. To use it, connect or clone the repository and place the skill folder in the skill directory supported by your AI tool.
