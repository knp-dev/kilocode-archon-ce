# Kilocode Archon Context Engineering

A development framework that streamlines software projects through structured workflows and intelligent task management.
This template project is an adaptation of claude workflows found in [Archon](https://github.com/coleam00/Archon) repo. It can be used as base of any development project.

## Overview

The Kilocode Context Engineering Workflow enhances development productivity through easy-to-use workflows that integrate with the Archon MCP server for task management and research capabilities. The system is designed to be used directly in Kilo Code chat with simple workflow commands.

## Using Workflows in Kilo Code Chat

The easiest way to use this system is through workflow commands directly in Kilo Code chat. Workflows are located in the `.kilocode/workflows/` folder and can be invoked with simple commands:

### Key Workflows

1. **Create Plan Workflow** - Transform requirements into implementation plans
   - Use in chat: `/create-plan.md`
   - Provide your requirements document when prompted

2. **Execute Plan Workflow** - Execute development plans with task tracking
   - Use in chat: `/execute-plan.md`
   - Provide your plan document when prompted

3. **Primer Workflow** - Set up project context
   - Use in chat: `/primer.md`
   - Useful for new projects or when switching contexts

### Simple Usage Examples

Instead of manually calling API functions, just use the workflow commands:

```
User: /create-plan.md

[Workflow executes and creates a comprehensive plan]

User: /execute-plan.md

[Workflow executes the plan with full task management]
```

## Project Structure

```
kilocode-context-engineering/
├── .kilocode/                    # Core configuration directory
│   ├── rules/
│   │   └── archon.md             # Archon integration rules
│   └── workflows/
│       ├── create-plan.md        # Requirements-to-plan workflow
│       ├── execute-plan.md       # Plan execution workflow
│       └── primer.md             # Project context workflow
├── .kilocodemodes                # Custom mode definitions
├── .gitignore                    # Git ignore configuration
├── INITIAL.md                    # Project initialization file
└── README.md                     # This file
```

## Archon Integration

The workflows automatically handle Archon MCP server integration for:

- **Task Management**: Creating and tracking development tasks
- **Knowledge Management**: Research capabilities for informed implementation
- **Project Organization**: Structured approach to managing projects

You don't need to manually call Archon functions - the workflows handle this for you.

## Getting Started

1. **Initialize your project**: Create an `INITIAL.md` file with basic project information
2. **Create a plan**: Use `/create-plan.md` with your requirements
3. **Execute the plan**: Use `/execute-plan.md` to implement with full task tracking

## Example Workflow

```
1. User provides requirements for a new feature
2. User runs: /create-plan.md
3. System creates comprehensive implementation plan
4. User reviews and approves the plan
5. User runs: /execute-plan.md
6. System implements the feature with:
   - Automatic task creation and tracking
   - Research-driven implementation
   - Built-in testing and validation
   - Progress reporting
```

## Best Practices

- Always start with `/create-plan.md` for new features
- Provide clear, specific requirements in your initial request
- Review the generated plan before execution
- Let the workflows handle task management automatically
- Use the research capabilities built into the workflows

## Custom Modes

The system includes specialized modes that are automatically used by workflows:

- **Validator Mode**: Creates automated tests for new features
- **Codebase Analyst Mode**: Analyzes project patterns and conventions

These modes are automatically invoked by workflows when needed.

---

*For detailed workflow instructions, see the files in `.kilocode/workflows/`.*
*For Archon integration details, see `.kilocode/rules/archon.md`.*