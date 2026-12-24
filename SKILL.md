---
name: design-art-gallery-digital
description: "art gallery landing-page design study — 'digital' theme/persona (pure HTML/CSS/JS, no build). Use when designing a 'digital'-style art gallery site aesthetic. The code is the work. art galleryの「digital」テーマLPのデザイン参照スキル。"
---

# design-art-gallery-digital

A landing-page **design study** for a fictional **digital**-theme art gallery (pure HTML + CSS + vanilla JS, no build, GitHub-Pages ready). Use this as a **style / design-system reference** when building a similar aesthetic.

架空の「digital」テーマのart gallery LP デザイン研究。同種の世界観を作るときの**スタイル／デザインシステム参照**として使う。

## When to use / 使いどころ
- **EN:** designing a 'digital'-style art gallery site — match its palette, typography and layout discipline.
- **JP:** 「digital」系のart galleryサイトを設計するとき。配色・タイポ・レイアウト規律を流用。

## Bundled assets / 同梱アセット
This skill folder is the reference implementation — start from these files:
- `index.html` — the whole page in one file: markup, CSS (design tokens are the custom properties in `:root`) and vanilla JS (seeded drawing, magnet lattice, HUD)
- `spec.md` — every decided value and why (see 「ボタンと配置の決まり（2026-12）」)
- `DESIGN_LEARNINGS.md` — what to carry into the next design
- `README.md` — full bilingual doc, brand context and series links

## Design reference / デザイン参照
_Lifted from the repo README — see README.md for the complete, bilingual version._

### Overview
| | |
|---|---|
| **Brand** | HEX |
| **Persona** | digital |
| **Live Site** | `design.art-gallery-digital.riumu.net` |

### Design Concept
- **Color**: True black `#000000` × off-white `#E6E6E6` × electric green `#00FF88` (alive or pressable) + red `#FF3C68` (sold) + blue `#1FA8FF` (hex IDs, licenses, upcoming drops). Small type is `#8F8F8F` (6.5:1); the dark grey `#3A3A3A` draws lines and button edges, never type
- **Typography**: JetBrains Mono (all, 12px and up) × Space Grotesk (hero title only) × Inter (long-form body, 16px)
- **Aesthetic**: Terminal × dark-mode native × generative canvas background. No photos: every picture is drawn from a seed
- **UX**: Fixed top/bottom HUD (block height + status). Drop hero with countdown + canvas preview; on a wide screen the bar, the drop, the totals and the status line fill the first screen. Hover, tap or Enter draws the next seed. Every artist is listed with a GitHub name, and the row leads to that artist's drop.
- **Header & menu**: One 84px bar (28px HUD + 56px row). Under 700px, "menu" prints the links below the bar like the output of `ls`; from 700px the same list sits in a row
- **Buttons**: 16px (mint) or 14px type, all 46px high, weight 500, square corners. One filled green button on the first screen; `[ ]` marks mint and connect. Demo buttons print their command and one plain sentence above the status line
- **Motion**: Magnet lattice: 15 × 15 dots over the preview lean toward the hand, brighten and spring back (after UI Moments "Magnet Grid"). The boot screen ends in 1.2s and can be skipped
- **Cursor**: A green crosshair set with CSS `cursor`, so it never lags behind the hand
- **Background**: Canvas2D particle field at 30fps cap.

### 概要
| | |
|---|---|
| **ブランド** | HEX |
| **ペルソナ** | digital |
| **公開URL** | `design.art-gallery-digital.riumu.net` |

### デザインコンセプト
- **カラー**: true black × off-white × electric green（動いている・押せる）+ red（売り切れ）+ blue（番号・ライセンス・これからの drop）。小さな文字は `#8F8F8F`（6.5:1）、濃い灰 `#3A3A3A` は線とボタンの枠だけで文字には使わない
- **フォント**: JetBrains Mono（全般、12px 以上）× Space Grotesk（ヒーローの題のみ）× Inter（長文、16px）
- **世界観**: ターミナル × dark-mode native × ジェネラティブ canvas 背景。写真は使わず、絵はすべて seed から描く
- **UX**: 固定 HUD（ブロック高度 + ステータス）。drop ヒーローに countdown + canvas プレビュー。広い画面では、頭の帯・drop・合計の数・状態行が最初の 1 画面に収まる。ホバー・タップ・Enter で次の seed を描く。アーティストには必ず GitHub の名前を添え、行はその作家の作品へつなぐ
- **頭の帯とメニュー**: 高さ 84px（計器 28px ＋ 名前とリンク 56px）。700px 未満は「menu」で、帯の下に `ls` の出力のようにリンクが並ぶ。700px 以上は同じリストを横に並べる
- **ボタン**: 文字は 16px（mint）か 14px、高さはどれも 46px、太さ 500、角は丸めない。緑の塗りは最初の画面に 1 つだけ。mint と connect には `[ ]` を付ける。見本のボタンは、状態行の上にコマンドと一文を出して返事をする
- **動き**: 磁石の格子。プレビューに重ねた 15 × 15 の点が手元へ寄って明るくなり、ばねで戻る（手本は UI Moments「Magnet Grid」）。起動の画面は 1.2 秒で終わり、飛ばせる
- **カーソル**: 緑の十字。CSS の `cursor` で替えるので、手の動きに遅れない
- **背景**: Canvas2D で粒子フィールド、30fps cap

## Tech / 技術
- Pure HTML + CSS Custom Properties + Vanilla JS + Canvas 2D
- Google Fonts CDN (JetBrains Mono + Space Grotesk + Inter)
- Native `popover` for the phone menu, container queries for the button rows, `subgrid` for the artist table
- No framework, no build step — GitHub Pages ready

## How to apply / 適用方法
1. Reuse the custom properties in the `:root` of `index.html` (color / type / spacing / easing tokens) as the design-system base.
2. Copy the `index.html` layout as the starting structure, then swap brand name and content.
3. Keep the palette, font pairing and layout discipline described above.

## Rules when reusing / 流用するときの決まり
- **Color / 色** — Keep the ground true black and raise only the type. `--fg-muted` is the darkest grey allowed for small type; `--border-strong` draws lines. Green means alive or pressable, blue an ID, a license or what is still to come, red sold: never swap them for decoration. / 地は真っ黒のまま、文字だけを明るくする。小さな文字は `--fg-muted` より暗くしない、`--border-strong` は線だけ。緑は「動いている・押せる」、青は「番号・ライセンス・これから」、赤は「売り切れ」で、飾りに使い回さない。
- **Type / 文字** — Mono everywhere, one display face for the drop title, one sans for paragraphs. Turn `tabular-nums` off in paragraphs: it widens Inter's hyphens. / 全部を等幅にし、題と文章だけ書体を替える。文章では `tabular-nums` を外す（Inter のハイフンまで広がる）。
- **Layout / 配置** — Bar, title, numbers, cards, lists and footer share `--gutter`. Choose the column count so the grid has no empty cell. Where a readout does not fit, drop it; do not shrink it. / 帯・題・数字・カード・一覧・フッターの左端を `--gutter` にそろえる。列の数は、空のセルが出ない数にする。狭い画面では計器の項目を減らし、字を小さくしない。
- **Menu & replies / メニューと返事** — The page talks like a terminal: the menu prints like `ls`, a demo button prints its command and one plain sentence above the status line. No modal, no toast card, no `href="#"`; a name with nowhere to go stays grey text. / 頁はターミナルのように応える。メニューは `ls` の出力、見本のボタンはコマンドと一文を状態行の上に出す。モーダル・浮いた札・`href="#"` は使わず、行き先の無い名前は灰の文字のまま置く。
- **Motion / 動き** — One idea, on the artwork only: dots on the crossings of the drawing's own grid lean toward the hand and spring back. Keep vertical swipes scrolling (`touch-action: pan-y`) and leave the arrow keys alone after a mouse click. / 動きは作品にだけ付ける。絵の格子の交わる所に点を重ね、手元へ寄せてばねで戻す。縦に払ったら頁が流れるようにし（`touch-action: pan-y`）、マウスで押したあとの矢印キーを奪わない。
- **Art / 絵** — One ID, one seed, one drawing, everywhere on the page. Hover may show another seed, but leaving brings the work back. Draw at the screen's pixel ratio so 1px lines stay sharp. / 番号 1 つに seed 1 つ、絵 1 つ。触れている間だけ別の seed を見せ、離れたら元の作品へ戻す。1px の線がにじまないよう、画面の細かさに合わせて描く。

---
> The brand is fictional (design study) — replace all brand/content. Full context: see **`README.md`**.
