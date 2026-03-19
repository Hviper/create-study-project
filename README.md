# create-study-project

A Claude Code skill that generates a complete, AI-tutored study project for any learning topic in seconds.

## What it does

Run `/create-study-project <topic>` and get a fully structured learning system with:

- **CLAUDE.md** — AI tutor configuration using Socratic teaching methodology
- **README.md** — Project overview with knowledge domains and learning paths
- **sessions/SESSION-TEMPLATE.md** — Template for recording each study session
- **progress/\<topic\>-study-tracker.md** — Progress tracker across all knowledge domains

The skill uses WebSearch to research your topic and generates customized knowledge domains, learning resources, and study paths — not a generic template.

## Installation

Copy the skill into your Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills/create-study-project
cp SKILL.md ~/.claude/skills/create-study-project/SKILL.md
```

## Usage

```bash
/create-study-project agent
/create-study-project web3
/create-study-project rust
/create-study-project "reinforcement learning"
```

You can also specify a target directory:

```bash
/create-study-project agent , 存放位置放在/path/to/dir这个目录下创建目录
```

Then start learning:

```bash
cd Agent-Study
claude
# Tell Claude: "我想了解 Agent 的基本概念"
```

## Generated project structure

```
Agent-Study/
├── CLAUDE.md                         # AI tutor instructions
├── README.md                         # Project overview
├── sessions/
│   └── SESSION-TEMPLATE.md           # Session log template
└── progress/
    └── agent-study-tracker.md        # Progress tracker
```

## How the AI tutor works

The generated CLAUDE.md configures Claude as a Socratic tutor that:

1. **Explores first** — asks what you already know before explaining
2. **Teaches deeply** — provides math formulas, runnable code, paper citations
3. **Checks understanding** — asks you to explain concepts back in your own words
4. **Adapts** — adjusts depth based on your responses
5. **Tracks progress** — creates session logs and updates the progress tracker after every session

## Example session

```
You: 我想学习 Agent 的 ReAct 框架

Claude: 好的！在开始之前，我想了解你的背景：
1. 你熟悉 LLM 的基本概念吗？
2. 有没有用过 LangChain 或类似框架？
3. 你更想从原理开始，还是直接看代码？

You: 了解 LLM 基础，没用过框架，想看代码

Claude: 很好！ReAct 的核心思想是交替进行 Reasoning 和 Acting...
[provides explanation, code example, paper citation]
[creates sessions/session-001-react-framework.md]
[updates progress/agent-study-tracker.md]
```

## Requirements

- [Claude Code](https://claude.ai/code) CLI
- Skills feature enabled (Claude Code 1.x+)

## Inspiration

Built on the methodology from [LLM-Study](https://github.com/aidis/LLM-Study) — a study system that achieved 82% mastery across 38 LLM topics in 23 sessions using this same Socratic AI-tutoring approach.

## License

MIT
