<div align="center">

<img src="assets/designed-logo.svg" alt="DESIGNED" width="380" />

<br /><br />

[![Antigravity](https://img.shields.io/badge/Antigravity-8E75B2?style=flat&logo=googlegemini&logoColor=white)](#install)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-D97757?style=flat&logo=claude&logoColor=white)](#install)
[![Codex](https://img.shields.io/badge/Codex-412991?style=flat&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSJ3aGl0ZSIgc3Ryb2tlLXdpZHRoPSIxLjgiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI+PGNpcmNsZSBjeD0iMTIiIGN5PSI2LjUiIHI9IjQuNSIvPjxjaXJjbGUgY3g9IjE2Ljc2IiBjeT0iOS4yNSIgcj0iNC41Ii8+PGNpcmNsZSBjeD0iMTYuNzYiIGN5PSIxNC43NSIgcj0iNC41Ii8+PGNpcmNsZSBjeD0iMTIiIGN5PSIxNy41IiByPSI0LjUiLz48Y2lyY2xlIGN4PSI3LjI0IiBjeT0iMTQuNzUiIHI9IjQuNSIvPjxjaXJjbGUgY3g9IjcuMjQiIGN5PSI5LjI1IiByPSI0LjUiLz48L3N2Zz4=&v=4)](#install)
[![Cursor](https://img.shields.io/badge/Cursor-18181B?style=flat&logo=cursor&logoColor=white)](#install)
[![License: MIT](https://img.shields.io/badge/License-MIT-F59E0B?style=flat)](LICENSE)

</div>

<br />

**Designed** is a multi-agent frontend orchestrator packaged as a portable `SKILL.md` for AI coding agents. It assigns every UI task across four specialized agents—**Principal Product Designer**, **Design Architect**, **Director of Design**, and **Principal Front-End Architect**—and verifies their work through a final **QA Gatekeeper**. Together, they block generic AI-slop patterns, prune dead code, and output scoped surgical diffs instead of full rewrites, cutting token consumption while keeping your workspace free of extra files.

## Install

* **Antigravity (Workspace)**
  ```bash
  curl -fsSL --create-dirs https://raw.githubusercontent.com/Prem17th/designed/main/SKILL.md -o .agents/skills/designed/SKILL.md
  ```
* **Antigravity (Global)**
  ```bash
  curl -fsSL --create-dirs https://raw.githubusercontent.com/Prem17th/designed/main/SKILL.md -o ~/.gemini/antigravity/skills/designed/SKILL.md
  ```
* **Claude Code**
  ```bash
  curl -fsSL --create-dirs https://raw.githubusercontent.com/Prem17th/designed/main/SKILL.md -o .claude/skills/designed/SKILL.md
  ```
* **Codex CLI**
  ```bash
  curl -fsSL --create-dirs https://raw.githubusercontent.com/Prem17th/designed/main/SKILL.md -o .codex/skills/designed/SKILL.md
  ```
* **Cursor**
  ```bash
  curl -fsSL --create-dirs https://raw.githubusercontent.com/Prem17th/designed/main/SKILL.md -o .cursor/skills/designed/SKILL.md
  ```
