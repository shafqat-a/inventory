# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Specify-enabled repository for feature specification and development workflow management. The project uses the Specify framework to manage feature specifications, implementation planning, and task generation through structured templates and automated workflows.

## Available Slash Commands

This repository has the following custom slash commands available:

- `/specify` - Create or update feature specifications from natural language descriptions
- `/plan` - Execute implementation planning workflow using the plan template to generate design artifacts
- `/clarify` - Identify underspecified areas in feature specs by asking targeted clarification questions
- `/tasks` - Generate actionable, dependency-ordered tasks.md for features based on design artifacts
- `/analyze` - Perform cross-artifact consistency and quality analysis across spec.md, plan.md, and tasks.md
- `/implement` - Execute the implementation plan by processing and executing all tasks defined in tasks.md
- `/constitution` - Create or update the project constitution from interactive or provided principle inputs

## Project Structure

- `.specify/` - Contains the Specify framework configuration
  - `templates/` - Template files for specifications, plans, and tasks
  - `scripts/` - Bash scripts for feature branch management and setup
  - `memory/` - Stores project constitution and memory artifacts
- `.claude/commands/` - Contains the slash command definitions and workflows

## Development Workflow

1. **Feature Specification**: Use `/specify "feature description"` to create a new feature specification and branch
2. **Clarification**: Run `/clarify` to identify and resolve ambiguous requirements
3. **Planning**: Use `/plan` to generate implementation plans and design artifacts
4. **Task Generation**: Run `/tasks` to create actionable development tasks
5. **Implementation**: Use `/implement` to execute the planned tasks
6. **Analysis**: Run `/analyze` to verify consistency across all artifacts

## Key Files and Templates

- `spec-template.md` - Template for feature specifications focusing on user requirements and acceptance criteria
- `plan-template.md` - Template for implementation planning and technical design
- `tasks-template.md` - Template for generating actionable development tasks
- `agent-file-template.md` - Template for agent-specific instructions

## Important Notes

- This repository uses feature branches created automatically by the `/specify` command
- No traditional package.json, build scripts, or source code exists yet - this is a specification-first project
- All workflows are designed to be non-technical and business-stakeholder friendly at the specification level
- The constitution.md file in `.specify/memory/` contains project-specific principles and guidelines
