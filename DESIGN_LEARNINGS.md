# HEX Design Learnings

## 目的

digitalペルソナは、エンジニア出身でETH/SOLを保有する25–40代のWeb3コレクター。彼らはDiscord常駐、GitHubで作品のコードを読む層であり、ホワイトキューブ的体験には何の権威も感じない。HEXでは、ターミナルとブロックチェーンエクスプローラそのものをWebの審美原則に据え、コードと作品が等価であるという思想を体現した。

このプラットフォームは架空ブランドであり、実在のプラットフォーム・作家・作品ではない。

## 設計したこと

- ヘッダーとフッターを HUD（Heads-Up Display）化し、ブロック高度と接続ステータスを常時表示。「いまブロックチェーン上にいる」という体感を作った。
- ヒーローは drop（販売開始）のカウントダウン+ canvas プレビュー。ホバーで再生成し、生成系作品の本質を直接見せる。
- アーティストの行には必ず GitHub の名前を置き、「コードを読める」ことを前提とした。店が架空なので名前は文字にし、行はその作家の作品へつなぐ。
- 背景に Canvas2D の粒子フィールドを 30fps cap で動かし、生命感のあるダークモードを成立させた。

## CSS

主要なCSS判断:

```css
:root {
  --bg: #000000;
  --fg: #E6E6E6;
  --fg-muted: #8F8F8F;       /* small type */
  --border-strong: #3A3A3A;  /* lines only */
  --accent: #00FF88;         /* electric green, terminal phosphor */
  --accent-2: #FF3C68;       /* sold */
  --accent-3: #1FA8FF;       /* hex IDs, licenses */
  --font-mono: 'JetBrains Mono', ui-monospace, monospace;
  --font-display: 'Space Grotesk', sans-serif;
  --font-sans: 'Inter', sans-serif;
}

/* HUD that survives scroll */
.bar, .hud-bottom {
  position: fixed;
  background: rgb(0 0 0 / .86);
  backdrop-filter: blur(8px);
}
.hud { height: 28px; font-size: 12px; letter-spacing: .02em; }

/* generative canvas behind everything */
#bg-canvas {
  position: fixed; top: 0; left: 0;
  width: 100%; height: 100lvh;   /* a phone's sliding address bar never resizes it */
  pointer-events: none;
  opacity: .85;
}
```

色は黒・白系の少数+蛍光グリーン+ステータス色（番号とこれからの青 / 売り切れの赤）に厳格に絞った。情報パネルの密度は CSS Grid と `font-variant-numeric: tabular-nums` で揃え、エンジニアが読みやすい数値ブロックを作った。

## アニメーション

- canvasの粒子は30fps cap、`prefers-reduced-motion: reduce` で静止画にする。
- 作品サムネは hover で別の seed を見せ（loadではなく interaction で動く）、離れると元の絵に戻す — 「インタラクションが作品の一部」であるため。
- ヒーローのプレビューでは、重ねた点の格子が手元へ寄って明るくなり、ばねで戻る。
- ローダーはコマンドが 5 行流れる 1.2 秒だけ。そのあとは、ブロック高度の数字がカウントアップする小さな動きで「生きている」感を維持。

## フォント

- 全般: `JetBrains Mono`
- Hero only: `Space Grotesk`
- 長文本文: `Inter`

JetBrains Monoはコード以外でも軸として機能する。Space Grotesk はヒーロー1箇所のみに使い、見出しが「コード以外の声」を持つことを示唆した。

## ボタン

ボタンはターミナルプロンプトの再解釈。

```
[ mint — 0.5 ETH ]   →   $ mint --drop 142
[ connect ]          →   $ connect --wallet
```

角括弧は、いちばん押してほしい 2 つ（mint と connect）の印で、触れると括弧が左右に開く。緑の塗りは mint の 1 つだけで、ほかは線と文字のみ。押すと、状態行の上に打ったコマンドと返事が出る。

## UI/UX

- 価格は ETH 表記が主、USD 換算は subtle に。
- License（CC0 など）は、価格と同じ並びに同じ大きさで出す。
- contract と verify は mint の隣に置き、買う前に確かめられる順にする。
- ナビは drops / artists / about と connect だけ。外のコミュニティの名前はフッターにまとめる。

## レイアウト

3カラム×2段の密なグリッドで、罫線はセルの間の 1px の隙間が作る。コードエディタの行番号ガターを参考に、作家の一覧は左端に 01〜06 の番号を通している。

スクロール時にもHUDが上下に貼り付き、画面の中央ペインだけがコンテンツとして移動する — ターミナルマルチプレクサ（tmux）の精神を踏襲。

## 2026-12 の見直し

- 「暗い」と「読めない」は別のもの。地は真っ黒のまま、文字だけを 4.5:1 以上に上げても、暗い画面の印象は変わらない。濃い灰は線に限る。
- カーソルは、CSS の `cursor` で絵だけを替える。スクリプトで追いかける十字は必ず遅れ、開いた直後は画面の真ん中に置き去りになる。
- `tabular-nums` は等幅でない本文に掛けない。Inter ではハイフンまで数字の幅になり、「on - chain」のように見える。
- 格子の列は `1.1fr .9fr` でなく `minmax(0, 11fr) minmax(0, 9fr)` と書く。字体が届く前に題が広がると、残りの列の合計が 1fr に満たず、右の絵が縮んで左へずれる。
- 磁石のような動きは作品にだけ付ける。点を絵の格子の交わる所に重ねると、触れていないときは絵の一部に見える。
