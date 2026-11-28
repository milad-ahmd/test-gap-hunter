> [!NOTE]
> **This skill lives in the main collection: [milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills/tree/main/skills/test-gap-hunter)**. Please ⭐ star it there; that's where updates land first.
> Docs: **https://milad-ahmd.github.io/agent-skills/skills/test-gap-hunter/** · Claude Code: `/plugin install all-skills --marketplace milad-ahmd/agent-skills`

<div align="center">

# 🧪 test-gap-hunter

**Find the riskiest untested code and write real tests for it. An Agent Skill for Claude Code, Cline, Cursor, Codex and other AI coding agents.**

[![License: MIT](https://img.shields.io/github/license/milad-ahmd/test-gap-hunter)](LICENSE)
[![Stars](https://img.shields.io/github/stars/milad-ahmd/test-gap-hunter?style=social)](https://github.com/milad-ahmd/test-gap-hunter)
![Category](https://img.shields.io/badge/category-Testing%20%26%20Quality-blue)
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

## 🔎 Sample output

`find_gaps.py` is plain Python 3 with no dependencies and only reads files and git. It reads Cobertura (`coverage.xml`) or LCOV (`lcov.info`) reports when they exist. Real output on the agent-skills repo itself, which has no coverage report, so every row is labelled a guess:

```text
$ python3 find_gaps.py --top 5

Test gaps: churn 2026-06-02..2026-11-28 (180 days) x untested
Evidence: no coverage report found; every row is a naming-convention GUESS
Test files seen: go 1, js 1, python 45. Skipped: fixture 51, test 47

   #   risk  churn  covered  funcs  evidence      path
   1    6.0      6     none      8  naming-guess  skills/skills-doctor/scripts/skills_doctor.py
   2    4.0      4     none      3  naming-guess  scripts/build_site.py
   3    3.0      3     none      2  naming-guess  scripts/site_home.py
   4    3.0      3     none      1  naming-guess  scripts/site_layout.py
   5    2.0      2     none      6  naming-guess  scripts/make_gif.py

skills/skills-doctor/scripts/skills_doctor.py (no paired test, biggest first):
  L127   main                             56 lines, 30 branches
  L31    check                            48 lines, 21 branches
  L104   gh_summary                       21 lines, 6 branches
  L87    gh_path                          7 lines, 3 branches
  L26    line_of                          3 lines, 1 branches

scripts/build_site.py (no paired test, biggest first):
  L55    main                             40 lines, 9 branches
  L29    load                             18 lines, 4 branches
  L49    write                            4 lines, 1 branches
…
```

The agent opens the top files, confirms the gap, and writes the few tests that matter most there, starting with the biggest untested branches.

## 🧩 More skills

See the full collection: **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 🤝 Contributing

This repo is a read-only mirror. Please open issues and PRs in **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 📄 License

[MIT](LICENSE) © Milad Ahmadi

<div align="center">

**If this skill saved you time, a ⭐ helps others find it.**

</div>
