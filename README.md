# skills-changelog

> Bilingual EN/JA changelog generator from git history

A [Claude Code](https://claude.ai/code) skill that generates bilingual EN/JA changelogs from git history, grouped by type (feat/fix/refactor/docs).

[日本語はこちら](./README.ja.md)

## Install

```bash
git clone https://github.com/torifo/skills-changelog /tmp/skills-changelog
cp -r /tmp/skills-changelog/changelog ~/.claude/skills/
```

## Usage

Use when preparing a release or updating `CHANGELOG.md`.

**What it does:**
1. Reads git log in a specified range (since last tag, date range, or between branches)
2. Groups commits by type (feat / fix / refactor / docs)
3. Outputs bilingual entries, excluding merge commits and AI attribution

**Output format:**
```markdown
## [v1.2.0] — 2026-05-13

### Features / 新機能
- Add user authentication system (#42)
  ユーザー認証システムを追加
```

## Related Skills

- [skills-commit](https://github.com/torifo/skills-commit) — bilingual commit workflow that feeds cleanly into this skill
