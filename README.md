# general-presentation

IBM Bob や Claude Code を使って、汎用的なプレゼンテーション資料（16:9 の PowerPoint 風 PDF スライド）を作成するためのリポジトリです。

- スライド本体: **LuaLaTeX (Beamer)** — [`latex-ppt-slide`](https://github.com/matsumon-development/latex-ppt-slide)
- 構成図・フロー図: **Typst + Fletcher** — [`typst-fletcher-diagram`](https://github.com/matsumon-development/typst-fletcher-diagram)
- レイアウト確認用の画像化: **Poppler (`pdftoppm`)**

スキルはそれぞれ独立したリポジトリで公開しており、このリポジトリからは `.bob/skills/` 配下に git submodule として取り込んでいます。
エージェントへの指示内容は [AGENTS.md](AGENTS.md)（IBM Bob が自動で読み込む）にまとめ、Claude Code 用の [CLAUDE.md](CLAUDE.md) から同じ内容を取り込んでいます。

## 使い方

1. submodule ごと clone する。
   ```bash
   git clone --recursive https://github.com/matsumon-development/general-presentation.git
   # すでに clone 済みで .bob/skills/ が空の場合
   git submodule update --init
   ```
2. 下記「環境構築」で必要なツールをインストールする。
3. このリポジトリを IBM Bob で開く。
4. Bob に依頼する。例:
   - 「`docs/design.md` をもとに、社内向けのシステム概要説明スライドを 8 枚程度で作って」
   - 「新サービスの提案資料を作って。構成図も入れて」
5. 成果物は `decks/<YYYYMMDD>-<topic>/slides.pdf` に出力されます。

## ディレクトリ構成

```
.
├── AGENTS.md                     # エージェント向けの作業指示（IBM Bob）
├── CLAUDE.md                     # Claude Code 用（AGENTS.md を取り込む）
├── .gitmodules
├── README.md
├── .bob/skills/
│   ├── latex-ppt-slide/          # スライド生成スキル（親・submodule）
│   └── typst-fletcher-diagram/   # 図生成スキル（子・submodule）
└── decks/                        # 作成した資料（デッキごとにディレクトリ）
    └── <YYYYMMDD>-<topic>/
        ├── slides.tex
        ├── slides.pdf
        └── figures/
```

## スキルの更新

スキル本体の修正は各スキルのリポジトリで行い、このリポジトリでは参照先のコミットを更新します。

```bash
# 各スキルの最新の main を取り込む
git submodule update --remote
git add .bob/skills
git commit -m "Update skills"
```

## 環境構築

必要なツールは以下の 3 つです。

| ツール | 用途 | 確認コマンド |
| --- | --- | --- |
| TeX Live（LuaLaTeX + 日本語環境） | スライドのビルド | `lualatex --version` |
| Typst | 図の生成 | `typst --version` |
| Poppler | PDF → PNG 変換（視覚チェック） | `pdftoppm -v` |

### macOS

#### 1. LaTeX（MacTeX）

フル版の MacTeX を推奨します（約 5GB。スキルで使うパッケージ・原ノ味フォントがすべて含まれます）。

```bash
brew install --cask mactex-no-gui
```

インストール後、新しいターミナルを開くか、以下でパスを通します。

```bash
eval "$(/usr/libexec/path_helper)"
lualatex --version
```

<details>
<summary>容量を抑えたい場合（BasicTeX + 必要パッケージ）</summary>

```bash
brew install --cask basictex
eval "$(/usr/libexec/path_helper)"

sudo tlmgr update --self
sudo tlmgr install \
  collection-langjapanese \
  collection-latexextra \
  collection-pictures \
  collection-fontsrecommended
```

`collection-langjapanese` に `luatexja` と原ノ味フォント（`haranoaji`）が含まれます。
`beamer` / `tcolorbox` / `booktabs` / `tikz` などは `collection-latexextra` と `collection-pictures` で入ります。

</details>

#### 2. Typst

```bash
brew install typst
typst --version
```

Fletcher パッケージ（`@preview/fletcher`）は初回コンパイル時に自動でダウンロードされます（インターネット接続が必要）。

#### 3. Poppler

```bash
brew install poppler
pdftoppm -v
```

### Linux（Ubuntu / Debian）

```bash
# LaTeX（日本語 + Beamer + tcolorbox 等）
sudo apt update
sudo apt install -y \
  texlive-luatex \
  texlive-lang-japanese \
  texlive-latex-extra \
  texlive-pictures \
  texlive-fonts-recommended

# Poppler
sudo apt install -y poppler-utils

# 図中の日本語フォント（Typst 用）
sudo apt install -y fonts-noto-cjk
```

Typst は apt に無い場合があるため、以下のいずれかで導入します。

```bash
# snap
sudo snap install typst

# または cargo（Rust 環境がある場合）
cargo install --locked typst-cli

# または GitHub Releases からバイナリを取得
# https://github.com/typst/typst/releases
```

> ディストリビューション付属の TeX Live が古く `luatexja` 関連でエラーになる場合は、
> [TeX Live 公式インストーラ](https://www.tug.org/texlive/quickinstall.html) で最新版を導入してください。

### Windows

```powershell
# LaTeX（TeX Live の公式インストーラを推奨: https://www.tug.org/texlive/windows.html）
# または MiKTeX（不足パッケージは初回ビルド時に自動インストール）
winget install MiKTeX.MiKTeX

# Typst
winget install --id Typst.Typst

# Poppler
winget install oschwartz10612.Poppler
```

インストール後、ターミナルを開き直して各コマンドにパスが通っていることを確認してください。
Typst の図で使う日本語フォントは Windows 標準の「Yu Gothic」が使われます。

## 動作確認

以下で最小構成のビルドができれば環境構築は完了です。

```bash
mkdir -p /tmp/presentation-check && cd /tmp/presentation-check

cat > test.tex <<'EOF'
\documentclass[aspectratio=169, 11pt]{beamer}
\usepackage{luatexja}
\usepackage[haranoaji, nfssonly, deluxe]{luatexja-preset}
\usepackage[most]{tcolorbox}
\usepackage{booktabs}
\begin{document}
\begin{frame}{動作確認}
  日本語スライドのビルドに成功しました。
\end{frame}
\end{document}
EOF
lualatex -interaction=nonstopmode -halt-on-error test.tex

cat > fig.typ <<'EOF'
#import "@preview/fletcher:0.5.8" as fletcher: diagram, node, edge
#set page(width: auto, height: auto, margin: 8pt)
#set text(font: ("Hiragino Kaku Gothic ProN", "Noto Sans CJK JP", "Yu Gothic"))
#diagram(node((0, 0), [クライアント]), edge("-|>"), node((1, 0), [サーバ]))
EOF
typst compile fig.typ fig.pdf

pdftoppm -png -r 100 test.pdf preview
ls preview*.png
```

## トラブルシューティング

| 症状 | 対処 |
| --- | --- |
| `.bob/skills/` 配下が空で Bob がスキルを認識しない | submodule が未取得。`git submodule update --init` を実行 |
| `lualatex: command not found` | TeX Live のパスが通っていない。macOS は `eval "$(/usr/libexec/path_helper)"` 後にターミナルを再起動 |
| `! LaTeX Error: File 'xxx.sty' not found.` | 不足パッケージを `sudo tlmgr install <パッケージ名>` で追加（BasicTeX 利用時に発生しやすい） |
| 初回の `lualatex` が非常に遅い | LuaLaTeX のフォントキャッシュ生成によるもの。2回目以降は速くなる |
| Typst で `failed to download package` | 初回はネット接続が必要。プロキシ環境では `HTTPS_PROXY` を設定 |
| Typst で `warning: unknown font family` | フォールバック候補のうち未インストールのフォントへの警告。いずれか1つが入っていれば問題ない |
| Typst の図で日本語が豆腐（□）になる | 日本語フォントが未インストール。Linux は `fonts-noto-cjk` を導入 |
