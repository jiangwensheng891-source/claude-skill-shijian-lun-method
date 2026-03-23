# Shijian Lun Method (实践论方法论)

A Claude Code Skill that transforms Mao Zedong's epistemological framework from *"On Practice"* (实践论) into a structured, iterative project methodology.

## Overview

> **Practice → Perceptual Knowledge → Rational Knowledge → Return to Practice → Re-cognition → Spiral Deepening**

This skill turns philosophical principles into a concrete 5-phase workflow:

| Phase | Name | Purpose |
|-------|------|---------|
| 1 | 感性调研 (Perceptual Research) | Gather raw project information without judgment |
| 2 | 整理提炼 (Rational Analysis) | Distill core contradictions and form structured understanding |
| 3 | 制定计划 (Planning) | Convert understanding into actionable steps with acceptance criteria |
| 4 | 动手执行 (Execution) | Implement while tracking actual vs. expected outcomes |
| 5 | 总结提升 (Review) | Summarize learnings, update understanding, start next cycle |

Each cycle deepens understanding. The process repeats until the goal is achieved.

## Installation

### Claude Code

1. Clone this repository
2. Copy `shijian-lun-method/` to your skills directory:
   ```bash
   cp -r shijian-lun-method/ ~/.claude/skills/
   ```
3. Restart Claude Code or reload skills

### Claude.ai

Upload the `shijian-lun-method/` directory as a ZIP file via the skills management interface.

## Trigger Phrases

Activate this skill when the user says:
- "按照实践论方法论来做这个项目"
- "用实践论的逻辑推进"
- "按实践论流程来"
- "实践→认识→再实践"

## Repository Structure

```
shijian-lun-method/
├── SKILL.md              # Main skill file with frontmatter
└── references/
    └── workflow.md       # Detailed phase-by-phase guide with templates
```

## Example Use Cases

- **Software Development**: Build features through structured调研 → analysis → planning → coding → review cycles
- **Research Projects**: Systematic literature review → hypothesis → experiment → analysis → iteration
- **Product Planning**: Market research → core problem identification → roadmap → execution → validation
- **Problem Solving**: Understand the problem deeply → find root cause → plan solution → execute → verify

## Core Principles

| Principle | Description |
|-----------|-------------|
| **Practice First** | All decisions must be grounded in real evidence |
| **Avoid Extremes** | Neither reckless overreach nor stubborn conservatism |
| **Unity of Knowledge & Action** | Theory and practice must align |
| **Embrace Failure** | Failure is an opportunity to correct understanding |
| **Understanding is Always Incomplete** | Stay open and humble at every stage |

## License

MIT
