# skills-changelog

> git履歴から英日バイリンガルの更新履歴を生成する

[Claude Code](https://claude.ai/code) のスキル。git履歴から英日バイリンガルの更新履歴を生成します。feat/fix/refactor/docsのタイプ別に分類。

[English README](./README.md)

## インストール

```bash
git clone https://github.com/torifo/skills-changelog /tmp/skills-changelog
cp -r /tmp/skills-changelog/changelog ~/.claude/skills/
```

## 使い方

リリース準備や `CHANGELOG.md` 更新時に使います。

**動作:**
1. 指定範囲の git ログを取得（最終タグ以降、日付範囲、ブランチ間など）
2. コミットをタイプ別に分類（feat / fix / refactor / docs）
3. マージコミット・AI帰属を除外し、英日バイリンガルエントリを出力

**出力フォーマット:**
```markdown
## [v1.2.0] — 2026-05-13

### Features / 新機能
- Add user authentication system (#42)
  ユーザー認証システムを追加
```

## 関連スキル

- [skills-commit](https://github.com/torifo/skills-commit) — このスキルと相性のよい英日バイリンガルコミット
