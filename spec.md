# HEX — design-art-gallery-digital Spec

**Status:** Approved
**Author:** torifo
**Created:** 2026-05-22
**Updated:** 2026-12-24

---

## 1. Overview

### Problem Statement
デジタル/Web3ネイティブのアートプラットフォーム（Feral File / Bright Moments / Art Blocks / Verse 級）は、伝統的ギャラリーUIをコピーすると「Web3を理解していないギャラリー」に見え、Web3的UIに振り切ると「投機プラットフォーム」に見える。コレクター層は「アート世界の信用」と「ブロックチェーンネイティブの正確性」の両方を求める。

### Goal
"HEX"（16進数の符牒）という架空のジェネラティブアート専門デジタルギャラリーのランディングページを実装し、**ターミナル美学 × リアルタイム風データ × ジェネラティブ背景** × **museum的キュレーション言語** が両立可能であることを検証する。

### Non-Goals
- 実際のウォレット接続・トランザクション
- リアルなブロックチェーンデータフィード
- マーケットプレース機能（floor price / volume の表示）
- ライト/ダーク切替（dark固定）

### Background
- HEX は本デザイン研究のために作成した架空ブランドであり、実在のプラットフォームではない
- `design-art-gallery-digital` リポジトリ予定
- art-gallery シリーズ第3作（デジタルネイティブ軸）

---

## 2. Persona

| 属性 | 詳細 |
|------|------|
| 年齢 | 25–40代 |
| 職業 | エンジニア・スタートアップ創業者・クリプトトレーダー・デジタルアーティスト |
| 資産 | ETH/SOL 保有、年間デジタルアート購入 0.5–50 ETH |
| 行動 | Discord 常駐、Twitter/X heavy user、Art Blocks / Feral File / Verse mint 参加 |
| 共鳴する価値 | コード = アート、generative、on-chain、エンジニア出身アーティスト、ライセンス透明性 |
| 嫌うもの | フィジカル中心のUI、ニュースレター強制、価格非公開、Web2的フォーム |
| 情報源 | Twitter/X, Discord, Farcaster, Are.na, Right Click Save |

---

## 3. User Stories

| ID | Persona | Want to | So that |
|----|---------|---------|---------|
| US-01 | Web3コレクター | 開いた瞬間に「ここはエンジニア出身者の場」と分かる | 信用判定が即座に成立する |
| US-02 | 同上 | 現在 mint 中の作品をリアルタイム風に見たい（残り数・経過時間） | 参加判断ができる |
| US-03 | 同上 | アーティストの GitHub / Twitter リンクを確認したい | コードの本物性を検証できる |
| US-04 | ジェネラティブアーティスト | プラットフォームの技術スタック・ライセンスを確認したい | 自作品の出品判断ができる |
| US-05 | 鑑賞者 | ジェネラティブの実行プレビュー（パラメータ違いで再生成）を見たい | 作品の世界観を体感できる |

---

## 4. Functional Requirements

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-01 | ローディング：ターミナル風 boot シーケンス（`$ initializing runtime...` から `$ ok.` まで 5 行）。合わせて 1.2 秒、押すか Esc で飛ばせる。動きを減らす設定では出さない | P0 |
| FR-02 | Canvas2D のジェネラティブ背景（粒子、30fps で抑える） | P0 |
| FR-03 | 固定 HUD：左上ブロック高度（偽データ）、右上 timestamp、下部 status line | P0 |
| FR-04 | ヒーロー：現在 drop タイトル + 残り mint 数 + 残り時間カウントダウン | P0 |
| FR-05 | 作品グリッド：thumbnail grid、各カードに hex ID `#A4F3` 表示。まだ始まっていない drop は mint 済みの数を「—」にし、先に見せる絵の数は「12 previews」と書く | P0 |
| FR-06 | ジェネラティブプレビュー：ホバー・タップ・Enter で Canvas が次の種（seed）から描き直され、点の格子が手元へ寄る | P0 |
| FR-07 | Drop 詳細：edition size, license (CC0/MIT/All Rights), artist GitHub。店が架空なので GitHub の名前は文字で置き、作家の行はその作家の作品へつなぐ | P0 |
| FR-08 | About セクション：technical stack (Ethereum L1 / Base / OP Mainnet)、契約・保存先・ライセンス・ソースの一覧 | P1 |
| FR-09 | Status / Stats ストリップ：total works, total artists, total drops（mono numerals）。drops は、いま mint 中の番号の 1 つ前までの数（drop_142 が mint 中なら 141） | P1 |
| FR-10 | カーソル：crosshair（緑の十字）。CSS の `cursor` で標準のカーソルの絵だけを替え、押せる所は標準の指のまま | P1 |
| FR-11 | スクロール時のターミナル風カーソル点滅（_） | P2 |
| FR-12 | モバイル対応（360px基準。リンクは「menu」で帯の下に `ls` の出力のように並べる） | P0 |
| FR-13 | グリッチ遷移（セクション切替時にスキャンライン1フレーム） | P2 |
| FR-14 | mint / connect / verify は押すと、下の状態行の上に「見本なので何も起きない」と返事を出す | P0 |

---

## 5. Design System

### Color Palette
```css
--bg:        #000000;   /* true black, terminal */
--bg-sub:    #0A0A0A;   /* ほぼ黒、セクション分離 */
--bg-card:   #111111;   /* カードバック */
--fg:        #E6E6E6;   /* off-white, 完全白を避ける */
--fg-muted:  #8F8F8F;   /* 小さな文字（黒地で 6.5:1、カードで 5.8:1） */
--fg-ghost:  #5E5E5E;   /* 題の「/」だけ（大きな文字で 3.2:1） */
--border:    #1F1F1F;   /* 細罫線、scanline 風 */
--border-strong: #3A3A3A;   /* 区切りの線とボタンの枠。文字には使わない */
--accent:    #00FF88;   /* electric green, terminal classic */
--accent-2:  #FF3C68;   /* error red, 売り切れ（sold） */
--accent-3:  #1FA8FF;   /* link blue, hex string */
```

### Typography
```css
--font-mono:    'JetBrains Mono', 'IBM Plex Mono', 'SF Mono', monospace; /* All */
--font-display: 'Space Grotesk', 'Inter', sans-serif;  /* ヒーロー大型のみ */
--font-sans:    'Inter', sans-serif;                   /* body 長文時のみ */
```
- Google Fonts CDN: JetBrains Mono (wght 400, 500, 700), Space Grotesk (wght 700), Inter (wght 400)。最初の描画を止めない形（`media="print"` から `all` へ）で読む
- 基本は全 mono（コード美学の徹底）
- ヒーロー巨大数字のみ Space Grotesk
- Display サイズ: clamp(3.4rem, 9.8vw, 9rem)
- Body サイズ: 14px / line-height 1.6 / mono、about の文章だけ 16px / 1.7 / Inter（`tabular-nums` は外す）
- HUD サイズ: 12px / mono / 灰（値は白、block と点は緑）。12px より小さい文字は置かない

### Numerals & Code
- 数値は必ず tabular-nums + mono
- hex ID は `#0xA4F3` 形式、accent-3 (青) で表示
- block height: `#19,824,310` カンマ区切り、緑
- timestamp: ISO 8601 形式 `2026-05-22T14:23:08Z`

### Spacing
```css
--section: 4rem;            /* 節の上下。900px から 6.5rem */
--gutter:  max(clamp(1rem, 4vw, 2.5rem), (100vw - 1360px) / 2);  /* 帯・節・フッターで共通の左右。中身は 1360px まで */
--hud:     28px;            /* 上下の計器の帯 */
--bar:     84px;            /* 頭の帯（計器 28px ＋ 名前とリンク 56px） */
/* drops-grid の gap: 1px;     セル間1px、grid 罫線として機能 */
```

### Motion
```css
--ease:    cubic-bezier(0.16, 1, 0.3, 1);
--spring:  cubic-bezier(0.3, 1.45, 0.5, 1);
/* loader: 各行 0.15s ずつ遅れて出て、0.95s から 0.25s で消える（合わせて 1.2s） */
/* bg: requestAnimationFrame, 30fps cap */
/* generative preview: hover / tap / Enter で次の seed を 1 フレームで描く */
/* lattice: 15 × 15 の点が手元へ寄る。寄る・戻る 0.45s --spring、明るさ 0.3s */
/* buttons: 角括弧が左右へ 3px 開く 0.25s、押すと scale .97 を 0.06s */
/* found: リンクで飛んだ先の行が緑に光り、2s で消える */
/* glitch: clip-path scanline jump 0.12s */
/* terminal cursor: blink 1s infinite step-end */
```

### Background Canvas
- Canvas2D で粒子フィールド
- 200 粒子（スマホは 80）、cursor 周辺で寄って明るくなる
- 色は accent green を低彩度で
- prefers-reduced-motion で静止画に切替

---

## 6. Architecture

```
index.html
├── .skip                # 本文へのリンク（選んだときだけ見える）
├── #bg-canvas           # Canvas2D ジェネラティブ背景
├── #loader              # boot シーケンス（1.2 秒）
├── header.bar
│   ├── .hud-top         # 左上 block高度 / 右上 timestamp
│   └── .bar-row         # "HEX_" / nav（drops, artists, about。700px 未満は popover）/ [ connect ]
├── main
│   ├── .hero#top
│   │   ├── .kicker      # > now minting · drop_142
│   │   ├── .drop-title  # 大型 Space Grotesk タイトル（h1）
│   │   ├── .drop-meta-line  # artist / edition / price / license / ends in（.countdown）
│   │   ├── .hero-actions    # [ mint ] / view contract / verify on etherscan
│   │   └── .preview     # ジェネラティブ プレビュー（button）+ .lattice 点の格子
│   ├── .stats-strip     # WORKS / ARTISTS / DROPS / VOLUME 数字
│   ├── section#drops    # 作品サムネ grid、hex ID + edition
│   ├── section#artists  # アーティストリスト + GitHub の名前。行はその作家の作品へ
│   └── section#about    # 技術スタック・ライセンス
├── .reply               # 見本のボタンの返事（状態行の上に出る）
├── .hud-bottom          # ステータスライン "status: live | latency: 12ms | ..."
└── footer               # 頁の中の節へのリンクと、外の名前（文字）
```

---

## 7. Key Design Decisions

| Decision | Chosen | Rationale |
|----------|--------|-----------|
| テーマ | Dark / true black | terminal native、コード環境の延長 |
| Display font | JetBrains Mono 中心 + Space Grotesk | 全 mono は重いので大型のみ可読性確保 |
| アクセント | electric green #00FF88 | terminal classic、Matrix系も継承 |
| 数値表記 | hex / tabular-nums / mono | エンジニア層への信号、信用形成の核 |
| HUD | 固定 top/bottom | "live system" 感、Web3 dapp の文法 |
| ヒーロー | drop title + countdown + preview。広い画面では合計の数と状態行までが最初の 1 画面に収まる | 「今 mint 中」が常に主役、現在性の演出 |
| 作品グリッド | 3 列 × 2 段（560px から 2 列、それより狭いと 1 列） | 6 作品で端数のセルを出さない |
| 価格 | ETH 単位、USD 併記（1 ETH ＝ $3,649、カードでは 1 ドル未満を切り捨て） | Web3 単位を主、法定通貨はサブ |
| ジェネラティブプレビュー | hover・tap・Enter で再生成。点の格子が手元へ寄って明るくなる | 「アルゴリズムが本体」を伝える最小UX。作品が触れた人に気づく |
| 絵と番号 | 同じ番号の作品は、どこでも同じ seed で描く。一覧は hover で別の seed を見せ、離れると元の絵に戻る | 「seed から決まる」という店の約束を画面でも守る |
| 背景 | Canvas2D | 単なる装飾ではなく「動いているプラットフォーム」感 |
| カーソル | crosshair（標準のカーソルの絵を替える。追いかける飾りは置かない） | エンジニアツール感 (Figma / Photoshop)。遅れて動くと狙いが外れる |
| カート | 表示せず "[ connect ]"。押すと見本だと返事をする | Web3文法、Web2 EC を拒否 |
| Texture | scanline / グリッチのみ | 紙質感は使わない (digital purity) |
| Loader | terminal boot 風、1.2 秒で終わり、飛ばせる | 第一印象でブランド人格確定 |

---

## ボタンと配置の決まり（2026-12）

| 項目 | 値 |
|------|-----|
| ボタン（標準） | 文字 16px・高さ 46px（mint） |
| ボタン（小） | 文字 14px・高さ 46px（connect / menu / view contract / verify） |
| 太さ・角丸 | 500・0（角を丸めない） |
| 主ボタン | 緑の塗りは最初の画面の mint だけ。ほかは線だけ |
| 角括弧 | mint と connect は `[ ]` を付ける。触れると括弧が 3px 開く |
| ヒーローのボタンの並び | 左の列が 400px 未満は縦に同じ幅、600px 未満は mint の下に 2 つ、それ以上は 1 行 |
| ほかのリンク | 押せる高さ 44px 以上。フッターは、白い下線つきが頁の中へのリンク、灰は名前だけ |
| 頭の帯 | 高さ 84px で固定（計器 28px ＋ 名前とリンク 56px）。`scroll-padding-top` は帯の高さ＋8px |
| スマホのメニュー | `popover`。帯の下に `[hex@node0] $ ls` と 3 行が上から順に出る。1 行 52px。700px から横に並べる |
| 節の間隔 | 上下 4rem（900px 未満）／ 6.5rem（900px 以上） |
| 左端 | 帯・見出し・数字・カード・一覧・フッターを `--gutter` の線にそろえる |
| 文字の色 | 本文 `--fg`、小さな文字 `--fg-muted`、題の「/」だけ `--fg-ghost`。`--border`・`--border-strong` は線だけ |
| 文字の大きさ | 最小 12px、一覧と値は 13〜14px、文章は 16px |
| 返事の行 | 見本のボタンを押すと、状態行の上に `$ mint --drop 142` と一文が出て、7 秒で引っ込む |
| 店らしい動き | 磁石の格子：プレビューの点が手元へ寄って育ち、明るくなり、離れるとばねで戻る。手本は UI Moments「Magnet Grid」（.45s・--spring）。キーでは矢印で動かす |

---

## 8. Layout Reference

### Hero (Desktop, Dark)
```
┌──────────────────────────────────────────────────────────┐
│ #19,824,310                          2026-05-22T14:23:08Z│  ← HUD
├──────────────────────────────────────────────────────────┤
│ HEX_               drops  artists  about  [ connect ]    │  ← nav mono
├──────────────────────────────────────────────────────────┤
│                                                          │
│  > NOW MINTING                                           │
│                                                          │
│  TERRA / 0xA4F3                  ┌─────────────────┐    │
│  ━━━━━━━━━━━━━━━━━━━━━━           │                 │    │
│  Edition 142 / 256                │  [GEN PREVIEW]  │    │  ← canvas, hover regen
│  Time remaining: 02:14:33         │  Click to seed  │    │
│                                   │                 │    │
│  License: CC0  • by @0xMartine    └─────────────────┘    │
│                                                          │
├──────────────────────────────────────────────────────────┤
│ > status: live | latency: 12ms | gas: 24 gwei            │  ← bottom HUD
└──────────────────────────────────────────────────────────┘
```

### Drops Grid (Desktop)
```
┌──────────────────────────────────────────────┐
│ ┌──────────┐ │ ┌──────────┐ │ ┌──────────┐  │
│ │ [PREVIEW]│ │ │ [PREVIEW]│ │ │ [PREVIEW]│  │  ← canvas thumbs
│ └──────────┘ │ └──────────┘ │ └──────────┘  │
│ #0xA4F3      │ #0xB291      │ #0xC014       │
│ TERRA        │ Drift Field  │ Solitude IV   │
│ 0.5 ETH      │ 1.20 ETH     │ 4.00 ETH      │
├──────────────┼──────────────┼───────────────┤  ← 1px の隙間が罫線
│ #0xD7E2      │ #0xE9B1      │ #0xF182       │
└──────────────────────────────────────────────┘
```

---

## 9. Accessibility

| 項目 | 実装 |
|------|------|
| コントラスト比 | fg #E6E6E6 on bg #000000 = 16.8:1、fg-muted #8F8F8F = 6.5:1（カード #111111 で 5.8:1） |
| アクセント | 緑 15.7:1、青 8.1:1、赤 6.1:1（どれも黒地） |
| 背景 | prefers-reduced-motion で静止画に。点の格子は動かさず、明るさだけ変える |
| カーソル crosshair | 標準のカーソルの絵を替えるだけなので、手の動きに遅れない。押せる所は標準の指のまま |
| キーボード | 先頭に「skip to main content」、選んだ所に緑 2px の枠。プレビューは Enter で次の seed、矢印で点の寄る所を動かす |
| 数値 | mint の進みは progressbar として読み上げる ("142 of 256") |
| ターミナル風アニメ | 1.2 秒で終わり、押すか Esc で飛ばせる。スクリプトが動かなくても消える |
| 言語 | `<html lang="en">` |

---

## 10. Tech & Deploy

- 単一 `index.html`、CSS Custom Properties、Vanilla JS
- 描画: ライブラリ無し、Canvas 2D だけ
- フォント: Google Fonts CDN（JetBrains Mono + Space Grotesk + Inter）
- 画像: 写真は使わず、すべて Canvas が seed から描く
- デプロイ: GitHub Pages, `design-art-gallery-digital` リポジトリ
- カスタムドメイン: `design.art-gallery-digital.riumu.net`

---

## 11. Inspiration & References

- feralfile.com — collector-grade NFT、museum 的キュレーション + Web3
- brightmoments.io — IRL/digital ハイブリッド、ターミナル風 UI
- artblocks.io — generative art の総本山、テクニカル UI
- verse.works — UK ベース、洗練された Web3 ギャラリー
- vercel.com / linear.app — Web3 ではないが mono/dark UI の参照
- vitalik.eth.limo — エンジニア出身者向け minimal UI

HEX は上記から「**全 mono + dark + 動くキャンバス + ジェネラティブ + 透明ライセンス**」を抽出した架空のブランド。NORE と HALF の真逆 (digital purity)。
