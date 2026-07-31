# Multi-Agent Coding Guidelines (Unity/C# & gstack)

This repository contains a "battle-tested" set of behavioral guidelines for LLM coding agents. It is designed to ensure consistency and high-quality output when using multiple AI tools simultaneously (e.g., GPT-5.6 Terra, Fable 5, and Gemini).

## The Dual-File System

To ensure portability across different coding tools, this repo uses a two-file redirection strategy:

1.  **`AGENTS.md`**: The "source of truth." Contains 100% of the instructions, constraints, and project-specific rules.
2.  **`CLAUDE.md`**: A one-line pointer used specifically by Claude Code to import the instructions from `AGENTS.md`.

## Key Features

- **Surgical Code Changes**: Instructions to minimize "code churn" and maintain existing project styles.
- **Unity & C# Optimization**: Specific best practices for game development, including performance caching and memory management.
- **gstack Integration**: Full support for `gstack` skills (e.g., `/goal`, `/loop`, `/browse`) and autonomous loop protocols.
- **Local LLM Routing**: A strict constraint to route internal LLM calls through local Claude Code instead of expensive external APIs, reducing token costs significantly.

## How to Use

1. **Clone or Copy**: Copy both `AGENTS.md` and `CLAUDE.md` into the root directory of your project.
2. **Customize**: Edit the **Harness** section in `AGENTS.md` to match your specific Unity version or CI/CD pipeline.
3. **Initialize Agents**: Start your coding agent (Claude Code, Codex, or Gemini). They will automatically detect these files and adhere to the guidelines.

## Behavioral Principles

- **Think Before Coding**: Agents must state assumptions and surface tradeoffs before implementation.
- **Simplicity First**: No speculative features or over-engineered abstractions.
- **Goal-Driven**: All tasks must be transformed into verifiable success criteria.

## Troubleshooting

If the `/browse` skill hangs or fails during setup, ensure Playwright is correctly installed by running:
```powershell
npx playwright install chromium

(Run in PowerShell as Administrator if on Windows)


### Why this README works:
- **Clarity**: It explains *why* there are two files (portability).
- **Instructional**: It tells the user (or your future self) exactly how to deploy these files into a new repo.
- **Specific**: It highlights the unique "Local LLM Routing" feature which is a major value-add for cost management.
- **Standardized**: It follows the text rules from your `AGENTS.md` (concise, no filler, no em-dashes).
