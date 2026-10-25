> [!NOTE]
> **This skill now lives in the main collection: [milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills/tree/main/skills/test-gap-hunter)**. Please ⭐ star it there; that's where updates land first.
> Docs: **https://milad-ahmd.github.io/agent-skills/skills/test-gap-hunter/** · Claude Code: `/plugin install all-skills --marketplace milad-ahmd/agent-skills`

<div align="center">

# 🧪 test-gap-hunter

**Find the riskiest untested code and write real tests for it. An Agent Skill for Claude Code, Cline, Cursor, Codex and other AI coding agents.**

[![License: MIT](https://img.shields.io/github/license/milad-ahmd/test-gap-hunter)](LICENSE)
[![Stars](https://img.shields.io/github/stars/milad-ahmd/test-gap-hunter?style=social)](https://github.com/milad-ahmd/test-gap-hunter)
![Category](https://img.shields.io/badge/category-Testing%20&%20Quality-blue)
![Works with](https://img.shields.io/badge/works%20with-Claude%20Code%20%7C%20Cline%20%7C%20Cursor%20%7C%20Codex-8A2BE2)

[Install](#-install) · [Usage](#-usage) · [How it works](skills/test-gap-hunter/SKILL.md) · [All skills](https://github.com/milad-ahmd/agent-skills)

</div>

> Part of **[agent-skills](https://github.com/milad-ahmd/agent-skills)**, a growing collection of practical skills for AI coding agents.

## 📦 Install

**One command (installs the whole collection):**

```bash
curl -fsSL https://raw.githubusercontent.com/milad-ahmd/agent-skills/main/install.sh | bash -s -- test-gap-hunter
```

**Manually (Claude Code):**

```bash
git clone https://github.com/milad-ahmd/test-gap-hunter /tmp/test-gap-hunter
mkdir -p ~/.claude/skills && cp -r /tmp/test-gap-hunter/skills/test-gap-hunter ~/.claude/skills/
```

**Per project:** copy `skills/test-gap-hunter` into `<project>/.claude/skills/`.
**Any other agent:** paste [`SKILL.md`](skills/test-gap-hunter/SKILL.md) into your rules or system prompt.

## 💬 Usage

Just ask your agent:

```text
Find test gaps in this project and write tests for the top 3
Add tests for src/billing
```

The full workflow, rules and output format are in [`SKILL.md`](skills/test-gap-hunter/SKILL.md).

## 🧩 More skills

See the full collection: **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 🤝 Contributing

Issues and PRs are welcome, especially real-world before/after examples.

## 📄 License

[MIT](LICENSE) © Milad Ahmadi

<div align="center">

**If this skill saved you time, a ⭐ helps others find it.**

</div>
