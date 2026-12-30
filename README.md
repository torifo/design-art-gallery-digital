[English](#english) | [日本語](#japanese)

---

<a id="english"></a>

# HEX — design-art-gallery-digital

> **"The code is the work."**

A design study exploring a fictional generative-art / Web3-native gallery — Feral File / Bright Moments / Art Blocks tier — targeting **engineer-background Web3 collectors aged 25–40** who hold ETH/SOL, live on Discord and Twitter/X, and demand license transparency.

HEX is a fictional platform created for this design study. It is not a real gallery, dealer, artist, or work.

## Overview

| | |
|---|---|
| **Brand** | HEX |
| **Persona** | digital |
| **Live Site** | [design.art-gallery-digital.riumu.net](https://design.art-gallery-digital.riumu.net/) |

## Design Concept

- **Color**: True black `#000000` × off-white `#E6E6E6` × electric green `#00FF88` (alive or pressable) + red `#FF3C68` (sold) + blue `#1FA8FF` (hex IDs, licenses, upcoming drops). Small type is `#8F8F8F` (6.5:1); the dark grey `#3A3A3A` draws lines and button edges, never type
- **Typography**: JetBrains Mono (all, 12px and up) × Space Grotesk (hero title only) × Inter (long-form body, 16px)
- **Aesthetic**: Terminal × dark-mode native × generative canvas background. No photos: every picture is drawn from a seed
- **UX**: Fixed top/bottom HUD (block height + status). Drop hero with countdown + canvas preview; on a wide screen the bar, the drop, the totals and the status line fill the first screen. Hover, tap or Enter draws the next seed. Every artist is listed with a GitHub name, and the row leads to that artist's drop.
- **Header & menu**: One 84px bar (28px HUD + 56px row). Under 700px, "menu" prints the links below the bar like the output of `ls`; from 700px the same list sits in a row
- **Buttons**: 16px (mint) or 14px type, all 46px high, weight 500, square corners. One filled green button on the first screen; `[ ]` marks mint and connect. Demo buttons print their command and one plain sentence above the status line
- **Motion**: Magnet lattice: 15 × 15 dots over the preview lean toward the hand, brighten and spring back (after UI Moments "Magnet Grid"). The boot screen ends in 1.2s and can be skipped
- **Cursor**: A green crosshair set with CSS `cursor`, so it never lags behind the hand
- **Background**: Canvas2D particle field at 30fps cap.

## Tech Stack

- Pure HTML + CSS Custom Properties + Vanilla JS + Canvas 2D
- Google Fonts CDN (JetBrains Mono + Space Grotesk + Inter)
- No framework, no build step — GitHub Pages ready

## Spec

See [spec.md](./spec.md) for the full design specification.

## Install as a skill / スキルとして導入

This repo ships a cross-agent **`SKILL.md`** (open standard) usable by both Claude Code and Codex CLI as a design-reference skill. Link the repo into the agent's skills directory:

このリポジトリは Claude Code / Codex CLI 共通の **`SKILL.md`**（オープン標準）を同梱し、デザイン参照スキルとして使えます。

```bash
# Claude Code
ln -s "$(pwd)" ~/.claude/skills/design-art-gallery-digital
# Codex CLI
ln -s "$(pwd)" ~/.codex/skills/design-art-gallery-digital
```

Restart the agent; it is matched automatically by the skill's `description` (skill name: `design-art-gallery-digital`). / エージェント再起動後、`description` に基づき自動マッチします。

## Part of

This repository is one of four design studies under the **art-gallery persona series**:

| Persona | Brand | Aesthetic |
|---------|-------|-----------|
| bluechip | NORE | Museum-grade white cube |
| emerging | HALF | DIY zine, anti-luxury |
| **digital** | HEX | Terminal, Web3 native |
| institutional | MASS | Scholarly, multilingual |

Navigator: [design showroom](https://design-showroom.riumu.net/)

---

<a id="japanese"></a>

# HEX — design-art-gallery-digital（日本語）

> **「コードが本体である」**

ジェネラティブアート / Web3 ネイティブのギャラリー（Feral File / Bright Moments / Art Blocks 級）のデザイン研究。**25–40代、ETH/SOL を保有しエンジニア出身の Web3 コレクター層** — Discord 常駐、Twitter/X heavy user、ライセンス透明性を要求する層 — に特化した架空プラットフォームのサイトです。

HEX は本デザイン研究のために作成した架空プラットフォームです。実在のプラットフォーム・ディーラー・作家・作品ではありません。

## 概要

| | |
|---|---|
| **ブランド** | HEX |
| **ペルソナ** | digital |
| **公開URL** | [design.art-gallery-digital.riumu.net](https://design.art-gallery-digital.riumu.net/) |

## デザインコンセプト

- **カラー**: true black × off-white × electric green（動いている・押せる）+ red（売り切れ）+ blue（番号・ライセンス・これからの drop）。小さな文字は `#8F8F8F`（6.5:1）、濃い灰 `#3A3A3A` は線とボタンの枠だけで文字には使わない
- **フォント**: JetBrains Mono（全般、12px 以上）× Space Grotesk（ヒーローの題のみ）× Inter（長文、16px）
- **世界観**: ターミナル × dark-mode native × ジェネラティブ canvas 背景。写真は使わず、絵はすべて seed から描く
- **UX**: 固定 HUD（ブロック高度 + ステータス）。drop ヒーローに countdown + canvas プレビュー。広い画面では、頭の帯・drop・合計の数・状態行が最初の 1 画面に収まる。ホバー・タップ・Enter で次の seed を描く。アーティストには必ず GitHub の名前を添え、行はその作家の作品へつなぐ
- **頭の帯とメニュー**: 高さ 84px（計器 28px ＋ 名前とリンク 56px）。700px 未満は「menu」で、帯の下に `ls` の出力のようにリンクが並ぶ。700px 以上は同じリストを横に並べる
- **ボタン**: 文字は 16px（mint）か 14px、高さはどれも 46px、太さ 500、角は丸めない。緑の塗りは最初の画面に 1 つだけ。mint と connect には `[ ]` を付ける。見本のボタンは、状態行の上にコマンドと一文を出して返事をする
- **動き**: 磁石の格子。プレビューに重ねた 15 × 15 の点が手元へ寄って明るくなり、ばねで戻る（手本は UI Moments「Magnet Grid」）。起動の画面は 1.2 秒で終わり、飛ばせる
- **カーソル**: 緑の十字。CSS の `cursor` で替えるので、手の動きに遅れない
- **背景**: Canvas2D で粒子フィールド、30fps cap

## 技術

- 純粋な HTML + CSS Custom Properties + Vanilla JS + Canvas 2D
- Google Fonts CDN（JetBrains Mono + Space Grotesk + Inter）
- ビルド不要で GitHub Pages 対応

## 仕様書

詳細は [spec.md](./spec.md) を参照。

## シリーズ

このリポジトリはアートギャラリー・ペルソナシリーズ4作のうちの1つ。
ナビゲーターページ: [デザインショールーム](https://design-showroom.riumu.net/)

## ライセンス

© 2026 torifo. All rights reserved.

無断での利用・改変・再配布はできません。

同梱の `SKILL.md` を手元のエージェントに読ませて、デザインの参考にすることはできます。
