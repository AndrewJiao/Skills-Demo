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
- **Documentation Generation**: Built-in skill for automatic README creation
