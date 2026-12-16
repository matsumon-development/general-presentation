---
name: typst-fletcher-diagram
description: Typst と Fletcher パッケージを用いて、コンポーネント配置や間隔を精密に制御したアーキテクチャ図・システム構成図・フロー図（ベクターPDF / PNG）を生成・視覚検証する。他のスキル（LaTeXスライド生成など）から図のパーツ作成として呼び出された場合や、「アーキテクチャ図を描いて」「Typstでシステム構成図を作って」と依頼されたときに使用する。
allowed-tools: Read Write Edit Bash(typst *) Bash(pdftoppm *) Bash(mkdir *)
---

# Typst (Fletcher) アーキテクチャ図生成スキル

システムのアーキテクチャ図、コンポーネント図、ネットワーク構成図、処理フロー図を **Typst (`@preview/fletcher:0.5.8`)** で記述し、余白が自動トリミングされた高品質なベクターPDFとして出力する。

## 1. レイアウト・作図の設計原則

1. **余白自動フィット（LaTeX / 資料埋め込み対応）**
   - 必ず `#set page(width: auto, height: auto, margin: 8pt)` を指定し、図のサイズにぴったり合ったPDFを出力する。
2. **グリッド座標による精密な距離制御**
   - `diagram(spacing: (横間隔, 縦間隔))` で全体の疎密を制御し、各 `node((x, y), ...)` の座標値（小数指定可）でコンポーネント同士の距離を意図通りに近づけたり離したりする。
3. **グループ枠（VPC・サーバ・境界）の正しい記述**
   - 複数ノードを囲む外枠は `node(enclose: (<node1>, <node2>), snap: false, layer: -1, ...)` を使用する。
   - **重要**: `snap: false` を必ず指定すること（省略すると内部ノードへの矢印が外枠に吸われて接続が崩れる）。
4. **ラベルと枠線の衝突回避**
   - 矢印上のラベルが境界線やノード枠に重なる場合は、`edge(..., label-pos: 0.65, label-side: left)` のように `label-pos`（`0.0〜1.0`）と `label-side`（`left` / `right` / `center`）を数値で微調整する。
5. **スライドと調和するカラーパレット**
   - 枠線・文字: ダークスレート（`#1E293B` / `#334155`）
   - コンポーネント背景: ソフトブルーグレー（`#D8E2EC`）
   - グループ境界背景: ライトスレート（`#E5E9F0`）
   - アクセント強調: ビジネスブルー（`#1D4ED8`）

---

## 2. ベーステンプレート（Fletcher 標準構成）

新規作図時は以下のヘルパー関数群をベースとして `.typ` ファイルを作成する。

```typst
#import "@preview/fletcher:0.5.8" as fletcher: diagram, node, edge

#set page(width: auto, height: auto, margin: 8pt)
#set text(
  font: ("Hiragino Kaku Gothic ProN", "Noto Sans CJK JP", "Yu Gothic"),
  size: 8.5pt,
  fill: rgb("#1E293B"),
)

// カラー定義
#let c-border = rgb("#334155")
#let c-comp-bg = rgb("#D8E2EC")
#let c-group-bg = rgb("#E5E9F0")
#let c-iface-head = rgb("#CBD5E1")
#let c-iface-body = rgb("#F8FAFC")
#let c-accent = rgb("#1D4ED8")

// 汎用コンポーネントボックス
#let comp-box(stereotype, title, width: auto, fill: c-comp-bg, inset: (x: 11pt, y: 7pt)) = {
  box(
    width: width,
    fill: fill,
    stroke: 0.75pt + c-border,
    radius: 2pt,
    inset: inset,
    align(center)[
      #if stereotype != none [
        #text(size: 7pt, fill: rgb("#475569"))[#stereotype]\
        #v(1pt)
      ]
      #text(size: 9pt, weight: "bold")[#title]
    ],
  )
}

// 2段構成ボックス（インタフェース・詳細リスト付きノード用）
#let detail-box(header-sub, title, items, width: 13em) = {
  box(
    width: width,
    stroke: 0.75pt + c-border,
    radius: 2pt,
    clip: true,
    stack(
      dir: ttb,
      block(
        width: 100%,
        fill: c-iface-head,
        inset: (x: 6pt, y: 4.5pt),
        align(center)[
          #if header-sub != none [
            #text(size: 7pt)[#header-sub]\
            #v(1pt)
          ]
          #text(size: 8.5pt, weight: "bold")[#title]
        ],
      ),
      line(length: 100%, stroke: 0.75pt + c-border),
      block(
        width: 100%,
        fill: c-iface-body,
        inset: (x: 7pt, y: 5.5pt),
        align(left)[
          #set text(size: 7.5pt)
          #set par(leading: 0.42em)
          #list(marker: [・], tight: true, body-indent: 0.25em, ..items)
        ],
      ),
    ),
  )
}

// 矢印ラベル整形
#let edge-label(main, sub: none) = align(center)[
  #set text(size: 7.5pt)
  #set par(leading: 0.35em)
  #main
  #if sub != none [\ #sub]
]

// 代表的な矢印スタイル
#let solid-arrow = (stroke: (paint: c-border, thickness: 0.8pt), marks: (none, ">"))
#let offers-arrow = (stroke: (paint: c-border, thickness: 0.8pt), marks: (none, "|>"))
#let use-arrow = (stroke: (paint: c-border, thickness: 0.8pt, dash: "dashed"), marks: (none, ">"))
