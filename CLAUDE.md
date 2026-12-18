# CLAUDE.md

このリポジトリの作業指示は `AGENTS.md`（IBM Bob と共通）にまとめている。

@AGENTS.md

## Claude Code での補足

- Claude Code は `.bob/skills/` を自動ではスキルとして認識しない。スライド作成を依頼されたら、以下の順でスキルを使う。
- (1) `latex-ppt-slide` / `typst-fletcher-diagram` がスキルとして利用可能（`~/.claude/skills/` にグローバル導入済み）なら、`Skill` ツールで呼び出す。
- (2) (1) が利用できない場合は、`.bob/skills/<スキル名>/SKILL.md` を `Read` で読み込み、その手順に従う。`.bob/skills/` が空なら `git submodule update --init` の実行をユーザーに提案する。
- 各スキルのディレクトリにある `AGENTS.md` / `CLAUDE.md` は、スキル自体のセットアップ用の指示なので、このリポジトリでの作業では従わない。
