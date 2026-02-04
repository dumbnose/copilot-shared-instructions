# Copilot Shared Instructions

This directory contains reusable GitHub Copilot instructions that can be shared across multiple projects as a git submodule.

## Structure

```
copilot-shared/
├── agents/                    # Reusable agent definitions
│   ├── chart-creator.md      # Mermaid diagram specialist
│   ├── custom-agent-builder.md # Agent creation helper
│   ├── issue-creator.md      # GitHub issue creation
│   ├── plan-mode.md          # Research before acting
│   ├── skill-builder.md      # Skill creation helper
│   └── work-item-planner.md  # Feature planning from issues
├── instructions/              # Workflow guidelines
│   └── feature-development-workflow.md
└── README.md                  # This file
```

## Usage

### As a Git Submodule

Add this to your project:

```bash
git submodule add <repo-url> .github/copilot-shared
```

### Referencing Shared Agents

Agents in this folder are automatically available to GitHub Copilot when placed under `.github/`.

### Project-Specific Customization

Keep project-specific instructions in:
- `.github/copilot-instructions.md` - Main project instructions
- `.github/agents/` - Project-specific agents
- `CLAUDE.md` - Project overview

## Conventions

### Agent Files
- Use `.md` extension
- Include YAML frontmatter with `description` and `tools`
- Reference `docs/` for project documentation (not `memory-bank/`)

### Instruction Files
- Keep workflows generic and applicable to any project
- Use relative paths that work in any repository
- Avoid hardcoded project-specific details

## Contributing

When adding new agents or instructions:
1. Ensure they are truly generic (not project-specific)
2. Use `docs/` as the standard documentation folder
3. Document any prerequisites or dependencies
4. Test in multiple projects before sharing
