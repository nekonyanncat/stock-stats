---
name: Stock Stats
description: 株統計サイト（GitHub Pages）のデザイン正本。色・フォント・余白・部品の値はすべてここで固定し、index.html はこの値を転記する。値を変える時は、まずこのファイルを直してから index.html に反映する。
colors:
  background: "#0F1115"
  surface: "#171A21"
  line: "#2A2E38"
  field: "#22262F"
  text-primary: "#E8EAEE"
  text-secondary: "#9AA3B2"
  ink-soft: "#C9CED8"
  accent: "#3B9FD9"
  up: "#E5534B"
  down: "#4A90D9"
  warn: "#D9A441"
  on-accent: "#FFFFFF"
  chart:
    accent-fill: "rgba(59,159,217,.12)"
    up-line: "rgba(229,83,75,.7)"
    down-line: "rgba(74,144,217,.7)"
typography:
  fontFamily: '"Hiragino Kaku Gothic ProN", "Noto Sans JP", sans-serif'
  body:
    fontSize: 14px
    lineHeight: 1.6
  h1:
    fontSize: 17px
    fontWeight: bold
  h2:
    fontSize: 15px
    fontWeight: bold
  h3:
    fontSize: 13px
  table:
    fontSize: 13px
  kpi-value:
    fontSize: 21px
    fontWeight: bold
  small:
    fontSize: 12px
  micro:
    fontSize: 11px
rounded:
  card: 8px
  control: 6px
  badge: 3px
spacing:
  page-x: 16px
  content-max: 1020px
  card-padding: 14px
  card-margin: 12px
  table-cell: "6px 8px"
components:
  header:
    background: "{colors.background}"
    borderBottom: "1px solid {colors.line}"
  tab-active:
    color: "{colors.text-primary}"
    borderBottom: "2px solid {colors.accent}"
  badge-hit:
    color: "{colors.up}"
    border: "1px solid {colors.up}"
  badge-miss:
    color: "{colors.down}"
    border: "1px solid {colors.down}"
  note:
    borderLeft: "3px solid {colors.warn}"
    color: "{colors.text-secondary}"
  button-primary:
    background: "{colors.accent}"
    color: "{colors.on-accent}"
    rounded: "{rounded.control}"
---

## Overview

株の予測・前兆・判定を集計する個人用の統計サイト。目的は「数字を正確に、迷わず読めること」で、装飾より判読性を優先する。ダークテーマ単色基調で、色は意味を持つ場所にだけ使う（上昇／下降、注意、操作の対象）。派手なグラデーション、アニメーション、絵文字アイコンは使わない。

## Colors

- **Background (#0F1115)**: ページ全体の背景。ヘッダーも同じ色で不透明にし、スクロール時に本文が透けないようにする。
- **Surface (#171A21)**: カード、表の見出し行、固定列の背景。
- **Line (#2A2E38)**: 罫線とカードの枠線。入力欄の枠もこれに統一する。
- **Field (#22262F)**: 入力欄・セレクト・フローチップの背景。グラフのグリッド線も同じ色で弱く見せる。
- **Text Primary (#E8EAEE)**: 本文と数値。
- **Text Secondary (#9AA3B2)**: ラベル、見出しの補助、注記、グラフの軸文字。
- **Ink Soft (#C9CED8)**: 用語集など、本文より一段落とした長文テキスト。
- **Accent (#3B9FD9)**: リンク、アクティブなタブの下線、見出しの左線、主要ボタン、グラフの主系列。
- **Up (#E5534B) / Down (#4A90D9)**: 日本の市場慣行に合わせ、上昇・プラス・的中は赤、下降・マイナス・外れは青。米国式（緑＝上昇）とは逆なので、取り違えないこと。この対応はサイト全体で絶対に崩さない。
- **Warn (#D9A441)**: 注意書きの左線と、正答率グラフの基準線50%（破線）。警告色としてだけ使い、通常の強調には使わない。
- **On Accent (#FFFFFF)**: アクセント色の上に乗る文字（ゲート画面のボタン）。

### 色分けの適用ルール（パッと見で分かるための約束）

- 予測方向と前兆の「側」は文字色で示す：上昇／上昇側は Up、下降／下降側は Down、様子見は Text Secondary。前兆パターンの文（例「25日平均からの下振れ -15.65%」）は、属する側の色で文ごと着色する。
- MA25乖離率は、前兆のしきい値である ±5% 以上で側の色＋太字にする。しきい値未満は無色（ただの数値として読ませる）。
- RSI は 70 以上で Up、30 以下で Down、それ以外は無色。
- BB幅パーセンタイルは 20 以下で Warn。スクイーズは方向を持たない前兆なので、Up/Down の色は付けない。
- 実際の変動と試算損益は、符号で色分けする（プラスは Up、マイナスは Down）。
- 正答率は 50% 以上で Up、未満で Down（的中バッジ＝Up の対応と揃える）。
- 強さ 3 と前兆「あり」は Accent＋太字で強調する。それ以外の強さ・「なし」は無色。

## Typography

フォントは端末標準の日本語ゴシック（Hiragino Kaku Gothic ProN / Noto Sans JP）に固定し、Webフォントは読み込まない（表示速度と、環境による見た目のブレ防止のため）。
階層は h1=17px、h2=15px、h3=13px、本文14px、表13px、注記12px、最小11px の7段階だけを使う。KPIの数値だけは21px太字で例外的に大きくする。数値は表の中で右揃えにし、桁の比較が目でできるようにする。

## Layout

コンテンツ幅は最大1020px、左右パディング16px。カードの縦マージンは12px、内側パディング14pxで統一する。表は横スクロール可能にし、先頭列（日付・指標）は左端に固定して、どれだけ横にずらしても行の主語が見えるようにする。長い文章の列だけ折り返しを許可し、途中で見切れないようにする。

## Elevation & Depth

影は使わない。階層は背景色の段差（Background → Surface）と1pxの罫線だけで作る。例外は固定列の右端に出す1pxの区切り線だけ。

## Shapes

角丸は3段階だけ：カードと details は8px、入力欄・ボタン・チップは6px、バッジは3px。新しく部品を足す時もこの3値以外を使わない。

## Components

- **Tabs**: 下線方式。選択中だけ Accent の2px下線＋本文色＋太字。ボタン自体に背景色は付けない。
- **KPI cards**: Surface 背景＋Line 枠。ラベル（12px、Secondary）、数値（21px太字）、補足（11px、Secondary）の3段固定。
- **Badges**: 判定結果専用。的中は Up、外れは Down の文字色＋同色の枠線、対象外・未判定は Secondary。塗りつぶしはしない。
- **Note**: Warn の左線3px＋Secondary 文字。データの注意点や読み取り上の注意にだけ使う。
- **Gate（パスワード画面）**: 入力欄は Field 背景＋Line 枠＋6px角丸、ボタンは Accent 背景＋白文字。エラー表示は Up 色。

## Do's and Don'ts

- 新しい色を index.html に直書きしない。必要なら先にこのファイルへトークンを追加し、CSS変数（:root）とグラフ用の定数 C の両方へ転記する。
- Up=赤／Down=青の対応を、グラフ・表・バッジのどこでも入れ替えない。
- グラフの系列色は Accent を主系列にし、比較線は Warn の破線、前兆の縦線は Up/Down の70%透過を使う。
- 絵文字をアイコン代わりに使わない。アイコンが要る場合は線画のSVGにする。
- ライトテーマは作らない（ダーク単独運用）。コントラストは Text Primary と Background の組み合わせを基準に保つ。
- フォントサイズ、角丸、余白は上記の段階以外の値を足さない。例外が要る時はこのファイルに理由ごと追記する。
