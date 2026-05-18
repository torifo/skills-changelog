---
name: changelog
description: Use when generating release notes or CHANGELOG.md updates from git history - produces bilingual EN/JA changelog grouped by type (feat/fix/refactor/docs)
---

# Changelog Generator

## Overview

Generate bilingual changelog entries from git history. Group commits by
type, format consistently, exclude merge commits and AI attribution.

## When to Use

- Preparing a new release
- Updating CHANGELOG.md
- Generating release notes for a PR
- Summarizing changes in a date range

## Workflow

### Step 1: Determine Range

```bash
# Since last tag
git log $(git describe --tags --abbrev=0)..HEAD --pretty=format:"%h %s"

# Date range
git log --since="2 weeks ago" --until="now" --pretty=format:"%h %s"

# Between branches
git log main..develop --pretty=format:"%h %s"
```

### Step 2: Categorize Commits

Parse commit subjects and group by prefix:

| Prefix | Category EN | Category JA |
|--------|-------------|-------------|
| feat:, Add | Features | 新機能 |
| fix:, Fix | Bug Fixes | バグ修正 |
| refactor: | Refactoring | リファクタリング |
| perf:, Optimize | Performance | パフォーマンス |
| docs:, Update doc | Documentation | ドキュメント |
| test: | Tests | テスト |
| chore:, Bump | Chores | その他 |

Skip:
- Merge commits (subject starts with "Merge")
- Revert commits (handle separately if needed)
- Commits with AI attribution

### Step 3: Format Output

```markdown
## [v1.2.0] — 2026-05-13

### Features / 新機能
- Add user authentication system (#42)
  ユーザー認証システムを追加
- Add export to PDF (#45)
  PDFエクスポートを追加

### Bug Fixes / バグ修正
- Fix incorrect total calculation (#43)
  合計計算の誤りを修正

### Documentation / ドキュメント
- Update README with installation steps (#44)
  READMEにインストール手順を追記
```

## Rules

1. ALWAYS bilingual (EN above, JA below for each entry)
2. Skip merge commits and AI attribution
3. Include PR/issue references when found in commit body
4. Group by type, then chronological within group
5. Use semantic version + date as section header

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Including merge commits | Filter `^Merge` from output |
| AI attribution leaks in | Exclude `Co-Authored-By: Claude` lines |
| Mixed languages in one bullet | Always bilingual format |
| Lost PR references | Parse `(#NN)` from commit messages |

## Red Flags — STOP

- "I'll skip the Japanese this time" → bilingual is required
- "Just paste the git log output" → categorize and format properly
- "AI commits should still be credited" → user convention: no AI attribution
