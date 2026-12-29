---
title: "Developer guide"
---

This guide explains how to prepare and submit code changes to Quollix.
The coding conventions in the [agents repository](https://github.com/quollix/agents) apply to both human contributors and coding agents.
Larger changes require enough programming experience to assess the tradeoffs and long-term maintenance costs.

## Before you submit

- **Small fixes** can go directly into a pull request (PR).
- **Bug reports** should include steps to reproduce the problem, the expected result and the actual result.
  Add screenshots or logs if useful.
- **New features** require a feature suggestion issue and approval from the Quollix maintainer before you open a PR.

## Submit a pull request

1. **Find the relevant issue** or open one if needed.
2. **Fork the repository** and create a branch.
   For changes tied to an issue, use `<issueNumber>-<title>` as the branch name.
3. **Make your changes**, run the relevant test suite and fix any failures.
4. **Submit a pull request** on GitHub.

## AI-assisted contributions

AI-assisted contributions are welcome.
You are responsible for understanding, reviewing and testing every change.
Keep the code as simple and lean as possible while preserving readability.
Follow the conventions and design patterns of the surrounding codebase.
The project rejects unreviewed or unnecessarily complex code.
