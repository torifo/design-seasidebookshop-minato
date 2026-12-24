---
name: design-seasidebookshop-minato
description: "seaside bookshop landing-page design study — 'minato' theme/persona (pure HTML/CSS/JS, no build). Use when designing a 'minato'-style seaside bookshop site aesthetic. 船を待つ、頁を綴じる. seaside bookshopの「minato」テーマLPのデザイン参照スキル。"
---

# design-seasidebookshop-minato

A landing-page **design study** for a fictional **minato**-theme seaside bookshop (pure HTML + CSS + vanilla JS, no build, GitHub-Pages ready). Use this as a **style / design-system reference** when building a similar aesthetic.

架空の「minato」テーマのseaside bookshop LP デザイン研究。同種の世界観を作るときの**スタイル／デザインシステム参照**として使う。

## When to use / 使いどころ
- **EN:** designing a 'minato'-style seaside bookshop site — match its palette, typography and layout discipline.
- **JP:** 「minato」系のseaside bookshopサイトを設計するとき。配色・タイポ・レイアウト規律を流用。

## Bundled assets / 同梱アセット
This skill folder is the reference implementation — start from these files:
- `index.html` — the whole page in one file: design tokens (CSS custom properties in `:root`), layout CSS, markup and a few lines of vanilla JS at the end. There is no separate CSS or JS file / CSS の変数・配置・JS もこの 1 枚に入っている
- `spec.md` — fixed values for the button, header, spacing, text colors, photos and motion / 決めた値の一覧
- `DESIGN_LEARNINGS.md` — why it is built this way, and pitfalls to avoid / そう作った理由と、つまずいた所
- `README.md` — brand context and install guide

## Design reference / デザイン参照
_Lifted from the repo README and spec.md._

### Overview
**seaside bookshop design research series** の「瀬戸内の小港」ペルソナ作品。

船を待つ旅人や、静かな島旅を好む30〜50代に向けて、便箋・港の掲示板・活版のような落ち着いたデザインで構成した。

### Brand
| | |
|--|--|
| **Brand** | 港綴じ |
| **Tagline** | 船を待つ、頁を綴じる。 |
| **Aesthetic** | 瀬戸内の白壁 × 便箋 × 活版 |
| **Target Persona** | 島旅の途中で静かに本を選ぶ30〜50代 |
| **Books** | 随筆、短篇、島の小冊子、便箋、旅の紙もの |
| **Color** | Paper `#f8f3e7` + Ai `#1f4d65`（押せるもの・棚の名）+ Ink `#172333`（見出し・来店の地）+ Rust `#a35a42`（判子の枠・印・船体）。文字は、本文 `#44545a`、朱 `#8c4631`、濃紺の上 `#e7ddce` |
| **Display Font** | Shippori Mincho（600）、判子・日付・時刻は BIZ UDMincho（700） |
| **Body Font** | Zen Kaku Gothic New |

### Design Approach
- ヒーローは縦書きの便箋と、瀬戸内の島影の写真の2カラム。見出しも本文も縦書きで、本文は罫のあいだに1行ずつ収める
- 棚分類を「凪」「島影」「便り」「灯台」にし、通常のジャンル名を避ける。4つの棚を点線の航路でつなぐ
- 店主の日誌を港の掲示板のように短い文章で配置
- 予約や購入より、船便に合わせた来店情報を重視する。営業時間は、開店から閉店へ渡し船が渡る形で見せる
- 写真は4枚。船の来ていない島影 → 開いた古い本 → 朝の港町 → 海を渡る渡し船の順に、待つ時間が進む
- スマホのメニューは、縦書きの便箋が頭の帯の下から引き出される
- 頭の帯は 64px・1 行で上に留まる。ボタンはスマホの「メニュー」1 つだけ（文字 14px・高さ 46px・角丸 0・藍の枠）。節の間隔は 3.5rem / 6rem の 2 段

## Tech / 技術
- Vanilla HTML / CSS / JS — single file (`index.html`)
- Google Fonts: Shippori Mincho, BIZ UDMincho, Zen Kaku Gothic New
- ビルドツール不要

## How to apply / 適用方法
1. Reuse the custom properties in the `:root` block of `index.html` (color / type / rule / spacing tokens) as the design-system base.
2. Copy the `index.html` layout as the starting structure, then swap brand name, content and photos (also `canonical`, `og:*` and the favicon, which carry this site's URL and mark).
3. Keep the palette, font pairing and layout discipline described above, and follow the rules below.

## 流用するときの決まり / Rules when reusing
- **縦書きは画面の高さから決める / Size vertical type from the height** — 見出しは `min(11vw, (100svh - 帯 - 上下の余白) / 5.3)`。5.3 は 5 字ぶんなので、字数が変わったら変える。縦書きを置く grid の行は `minmax(0,1fr)` にする。スマホは横書き 2 行。 / Derive the headline size from `svh` as well as `vw` (5.3 = five characters), give its grid row `minmax(0,1fr)`, and fall back to two horizontal lines on phones.
- **罫のあいだに字を書く / Write between the rules** — 本文の行の高さを `--rule`（42px）と同じにし、左端を罫の位置に合わせる。罫を濃くするのは最初の画面の便箋だけ。 / Match the lead's line-height to `--rule` and start it on a rule; darken the rules only on the hero letter.
- **色は役で分ける / One role per color** — 朱 `--rust` は判子の枠・印・船体、朱の文字は `--rust-text`、押せるものは藍 `--ai`。傾いた判子は押せない飾りなので、ボタンを朱の枠にしない。 / Rust for stamps and marks, `--rust-text` for text, indigo for anything clickable; never style a button like the stamp.
- **写真は写り込んだ字まで読む / Read the signs inside each photo** — 行き先の札・船会社のロゴ・地名が瀬戸内と食い違うものは使わない。`.pic` で地の生成りを掛け合わせ、最初の写真は空を便箋の地へ溶かす。観光案内のような派手な写真や購入ボタンは置かない。 / Reject photos whose signs or logos contradict the place; multiply the paper color over them and fade the hero sky into the letter. No tourist-brochure shots, no buy buttons.
- **動きは渡し船だけ / The ferry is the only signature motion** — 営業時間の行に付ける。少し引いてから桟橋を離れ（深さは `--pull`）、向こう岸で止まる。回し続けない。動きを減らす設定では、開店の側に着いた形のまま読める。 / It backs off slightly, crosses from opening to closing time and stops; with reduced motion it stays moored and the hours still read.
- **メニューも便箋 / The menu is a letter too** — スマホの行き先は `popover` の縦書きの紙。帯の下から引き出し、右から左へ並べるのは `row-reverse` に任せて HTML の順は変えない。 / On phones the links open as a vertical letter pulled from under the header; use `row-reverse` for the right-to-left order and keep the DOM order.

---
> The brand is fictional (design study) — replace all brand/content. Full context: see **`README.md`**.
