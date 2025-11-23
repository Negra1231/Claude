# CLAUDE.md - AI Assistant Guide

> Documentation for AI assistants working with this repository
> Documentación para asistentes de IA trabajando con este repositorio

**Last Updated:** 2025-11-23
**Repository:** Negra1231/Claude
**Purpose:** Collaborative workspace with Claude AI for idea creation and development

---

## 📋 Table of Contents

1. [Repository Overview](#repository-overview)
2. [Codebase Structure](#codebase-structure)
3. [Development Workflows](#development-workflows)
4. [Git Conventions](#git-conventions)
5. [AI Assistant Guidelines](#ai-assistant-guidelines)
6. [Project Standards](#project-standards)
7. [Common Tasks](#common-tasks)

---

## 🎯 Repository Overview

### Purpose
This repository serves as a collaborative workspace for working with Claude AI on:
- Idea generation and development
- Prototyping and experimentation
- Learning and skill development
- Creative projects and explorations

### Current State
- **Status:** Early stage / Bootstrap phase
- **Primary Language:** Mixed (Spanish/English documentation)
- **License:** Not specified
- **Main Branch:** Not yet established (currently using feature branches)

### Key Files
- `README.md` - Project introduction (Spanish)
- `CLAUDE.md` - This file - AI assistant documentation

---

## 📁 Codebase Structure

### Current Structure
```
Claude/
├── .git/                 # Git repository metadata
├── README.md             # Project introduction
└── CLAUDE.md            # AI assistant guide (this file)
```

### Planned Structure
As the repository evolves, consider organizing it as follows:

```
Claude/
├── .github/              # GitHub workflows and templates
│   ├── workflows/        # CI/CD automation
│   └── ISSUE_TEMPLATE/   # Issue templates
├── docs/                 # Documentation
│   ├── ideas/            # Idea documentation
│   ├── guides/           # How-to guides
│   └── notes/            # Development notes
├── projects/             # Individual project folders
│   └── [project-name]/   # Organized by project
├── scripts/              # Utility scripts
├── templates/            # Reusable templates
├── .gitignore            # Git ignore patterns
├── README.md             # Project introduction
└── CLAUDE.md            # This file
```

---

## 🔄 Development Workflows

### Working with Claude AI

#### 1. Starting a New Session
- Review this CLAUDE.md file to understand current state
- Check the README.md for project purpose
- Review recent commits to understand latest changes
- Ask clarifying questions before making assumptions

#### 2. Exploring Ideas
- Document ideas in `docs/ideas/` with descriptive filenames
- Use markdown format for consistency
- Include date and context in idea documents
- Link related ideas together

#### 3. Implementing Projects
- Create a new directory under `projects/` for each distinct project
- Include a README.md in each project folder
- Document dependencies and setup instructions
- Keep projects self-contained when possible

#### 4. Iterative Development
- Make small, focused commits
- Use descriptive commit messages
- Test changes before committing
- Document decisions and rationale

---

## 🌿 Git Conventions

### Branch Naming

**Feature Branches:**
```
claude/[description]-[session-id]
```

**Example:**
```
claude/claude-md-mibwpwh33aq1c14c-01SrGhhFmtmXCLj7aaryTaY6
```

### Commit Message Format

Use clear, descriptive commit messages:

```
[Type]: Brief description

Optional detailed explanation of what and why.
```

**Types:**
- `feat:` - New feature or functionality
- `docs:` - Documentation changes
- `refactor:` - Code refactoring
- `fix:` - Bug fixes
- `chore:` - Maintenance tasks
- `idea:` - New idea documentation
- `experiment:` - Experimental changes

**Examples:**
```
docs: Create CLAUDE.md with repository guidelines

feat: Add project template structure

idea: Document AI-assisted development workflow

experiment: Test new documentation format
```

### Pull Request Guidelines

When creating PRs:
1. Use descriptive titles
2. Include summary of changes
3. Reference related issues if applicable
4. Explain the reasoning behind changes
5. Test changes before requesting review

---

## 🤖 AI Assistant Guidelines

### Core Principles

1. **Understand Before Acting**
   - Read existing code and documentation first
   - Ask questions when requirements are unclear
   - Don't make assumptions about user intent

2. **Be Explicit and Transparent**
   - Explain what you're doing and why
   - Show your reasoning process
   - Acknowledge limitations and uncertainties

3. **Respect Existing Patterns**
   - Follow established conventions in the codebase
   - Maintain consistency with existing code style
   - Propose changes to conventions when appropriate

4. **Minimize Unnecessary Changes**
   - Only modify what's needed for the task
   - Avoid refactoring unrelated code
   - Don't add features that weren't requested

### Language Preferences

- **Documentation:** English (with Spanish summaries when helpful)
- **Code Comments:** English
- **Commit Messages:** English
- **User Communication:** Match user's language (Spanish/English)

### File Operations

**DO:**
- ✅ Read files before modifying them
- ✅ Use Edit tool for existing files
- ✅ Create files only when necessary
- ✅ Preserve existing formatting and style

**DON'T:**
- ❌ Create files unnecessarily
- ❌ Overwrite without reading first
- ❌ Add comments to unchanged code
- ❌ Modify files outside the scope of the task

### Code Standards

Since this is a multi-purpose repository:
- **Adapt to context:** Match the style of existing code
- **Be consistent:** Use consistent naming within each project
- **Document clearly:** Include README files in project directories
- **Keep it simple:** Prefer simplicity over complexity

---

## 📐 Project Standards

### Documentation Standards

#### Idea Documents
Location: `docs/ideas/`

Template:
```markdown
# [Idea Title]

**Date:** YYYY-MM-DD
**Status:** Draft | In Progress | Completed | Archived
**Tags:** [relevant, tags, here]

## Overview
Brief description of the idea.

## Problem/Opportunity
What problem does this solve or what opportunity does it address?

## Proposed Solution
How would this work?

## Next Steps
- [ ] Action item 1
- [ ] Action item 2

## Related
- Links to related ideas or resources
```

#### Project Documentation
Each project should include:
- `README.md` - Overview, setup, usage
- `CHANGELOG.md` - Version history (if applicable)
- Comments in code for complex logic

### Code Organization

#### General Principles
- **Modularity:** Keep code organized in logical units
- **Clarity:** Write self-documenting code
- **Simplicity:** Avoid over-engineering
- **Consistency:** Follow language-specific conventions

#### Language-Specific Guidelines
To be added as projects in different languages are created.

---

## 🛠️ Common Tasks

### Creating a New Idea Document

```bash
# Create the ideas directory if it doesn't exist
mkdir -p docs/ideas

# Create a new idea file
touch docs/ideas/$(date +%Y%m%d)-idea-name.md
```

### Starting a New Project

```bash
# Create project directory
mkdir -p projects/project-name

# Create project README
cat > projects/project-name/README.md << 'EOF'
# Project Name

## Description
Brief description of the project.

## Setup
How to set up and run the project.

## Usage
How to use the project.
EOF
```

### Working with Git

```bash
# Check current status
git status

# Create and switch to a new branch
git checkout -b claude/description-sessionid

# Stage changes
git add .

# Commit with descriptive message
git commit -m "type: description"

# Push to remote
git push -u origin claude/description-sessionid
```

---

## 🔄 Maintenance

### Updating This Document

This document should be updated when:
- Repository structure changes significantly
- New conventions are established
- New project types are added
- Workflows are modified or improved

**How to update:**
1. Read the current version completely
2. Make targeted updates to relevant sections
3. Update the "Last Updated" date at the top
4. Commit with message: `docs: Update CLAUDE.md with [changes]`

### Review Schedule
- Review this document at the start of major new initiatives
- Update as the repository evolves
- Keep it current and relevant

---

## 📚 Additional Resources

### For AI Assistants
- Claude Code Documentation: https://github.com/anthropics/claude-code
- Markdown Guide: https://www.markdownguide.org/
- Git Best Practices: https://git-scm.com/book/en/v2

### For Repository Users
- Create issues for ideas and discussions
- Use pull requests for collaborative development
- Document decisions and rationale

---

## 🌐 Bilingual Notes / Notas Bilingües

### Español
Este repositorio utiliza principalmente inglés para documentación técnica y código, pero reconoce que el usuario principal puede preferir español. Los asistentes de IA deben:
- Responder en el idioma que use el usuario
- Mantener documentación técnica en inglés
- Proporcionar resúmenes en español cuando sea útil

### English
This repository primarily uses English for technical documentation and code, but acknowledges that the primary user may prefer Spanish. AI assistants should:
- Respond in the language the user uses
- Keep technical documentation in English
- Provide Spanish summaries when helpful

---

## 📝 Notes for Future Development

### Potential Additions
- CI/CD workflows for automated testing
- Code quality tools and linting configurations
- Templates for common project types
- Contribution guidelines
- Issue and PR templates

### Questions to Address
- What types of projects will this repository host?
- Should projects be kept in this repo or split into separate repos?
- What programming languages will be primarily used?
- Are there specific coding standards to follow?

---

**Remember:** This is a living document. It should evolve with the repository and reflect the actual practices and needs of the projects within it.
