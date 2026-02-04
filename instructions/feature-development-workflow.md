# Feature Development Workflow

This document provides guidelines for developing new features using a documentation-first approach.

## 1. Documentation First
- **Consider documentation before coding** - Clear requirements lead to better implementations
- Read project context: `README.md`, `CLAUDE.md`, or `docs/` folder

## 2. Feature Documentation Structure

For significant features, create documentation in `docs/features/<feature-name>/`:

```
docs/
  features/
    my-feature/
      prd.md         # Product requirements document
      design.md      # Technical design (optional)
```

### PRD (Product Requirements Document)
Should include:
- Summary and motivation
- User stories and acceptance criteria
- Technical approach
- Edge cases and error handling
- Test strategy

### Design Document (for complex features)
Should include:
- Architecture decisions
- API design
- Data models
- Integration points

## 3. Planning Workflow

1. **Understand the requirement** - Read issues, discuss with stakeholders
2. **Create/update documentation** - Write PRD before coding
3. **Review and refine** - Get feedback on the approach
4. **Implement** - Follow the documented plan
5. **Update documentation** - Keep docs in sync with implementation

## 4. Using Plan Mode

When asked to plan a feature:
1. Read all relevant context (issues, existing code, documentation)
2. Present a clear strategy before making changes
3. Ask clarifying questions if requirements are unclear
4. Document decisions and trade-offs

## 5. Best Practices

- **Keep documentation focused** - Don't over-document simple changes
- **Update as you go** - Documentation should evolve with the code
- **Be specific** - Vague requirements lead to rework
- **Include acceptance criteria** - How will you know when it's done?

## Summary

- Documentation is a tool to clarify thinking, not bureaucracy
- Use it appropriately based on feature complexity
- Keep documentation close to the code it describes
- Update docs when implementation differs from the plan
