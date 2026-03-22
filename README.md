# OpenCode Demo Project

An interactive CLI tool demonstration project showcasing OpenCode Agent Skills capabilities.

## Overview

This repository serves as a practical example of how to use and configure OpenCode Agent Skills. It includes comprehensive documentation on skill creation, configuration, and usage patterns. The project demonstrates the integration of AI agents with reusable skill modules for enhanced software engineering workflows.

## Features

- **Skill-based Architecture**: Define reusable AI agent behaviors through SKILL.md files
- **Flexible Configuration**: Support for project-level and global skill definitions
- **Permission Control**: Granular permission settings for skill access
- **Multiple Skill Paths**: Compatible with OpenCode, Claude, and Agent skill formats
- **Interactive Tool Integration**: Skills can leverage all available agent tools seamlessly

## Tech Stack

- **Runtime**: Node.js (Bun)
- **Core Package**: @opencode-ai/plugin v1.2.27
- **Validation**: Zod (v3, v4, mini variants)
- **Documentation Format**: Markdown with YAML frontmatter
- **Skill Framework**: OpenCode Agent Skills SDK

## Getting Started

### Prerequisites

- Node.js v16+ or Bun v1.0+
- Git
- OpenCode CLI (latest version recommended)

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd demo_project
```

2. Install dependencies:
```bash
bun install
# or
npm install
```

### Usage

Skills are loaded using the `skill` tool in OpenCode:

```javascript
skill({ name: "generate-readme" })
```

Available skills are shown in the agent's tool descriptions:

```
<available_skills>
  <skill>
    <name>generate-readme</name>
    <description>Analyze project structure and generate comprehensive README.md</description>
  </skill>
</available_skills>
```

## Project Structure

```
demo_project/
├── .git/                      # Git repository
├── .opencode/                 # OpenCode configuration
│   ├── skills/               # Custom skills
│   │   └── generate-readme/  # Generate README skill
│   │       └── SKILL.md
│   ├── node_modules/         # Dependencies
│   ├── package.json          # Project dependencies
│   ├── bun.lock              # Lock file
│   └── .gitignore            # Git ignore rules
├── SKILLS_GUIDE.md           # Skills usage guide (Chinese)
└── README.md                 # This file

## Development

### Setup

Skills follow a standardized directory structure at `.opencode/skills/<name>/SKILL.md`:

```bash
# Create a new skill
mkdir -p .opencode/skills/my-skill

# Edit the SKILL.md file
cat > .opencode/skills/my-skill/SKILL.md << 'EOF'
---
name: my-skill
description: Description of what this skill does
---

## What I Do

Describe your skill's functionality here.
EOF
```

### Commands

Since this is a documentation project, no build scripts are required. The main operations are package management:

| Command | Description |
|---------|-------------|
| `bun install` | Install dependencies using Bun |
| `npm install` | Install dependencies using npm |
| `bun update` | Update dependencies |
| `bun run <script>` | Run package scripts (if defined) |
```
- **Documentation Generation**: Built-in skill for automatic README creation
