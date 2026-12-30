# 港綴じ — design-seasidebookshop-minato

> **架空ブランド注記**: 港綴じは本デザイン研究のために作成した架空書店です。実在の店舗・商品ではありません。

**Live**: https://design.seasidebookshop-minato.riumu.net/

## Overview

**seaside bookshop design research series** の「瀬戸内の小港」ペルソナ作品。

船を待つ旅人や、静かな島旅を好む30〜50代に向けて、便箋・港の掲示板・活版のような落ち着いたデザインで構成した。

## Brand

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

## Design Approach

- ヒーローは縦書きの便箋と、瀬戸内の島影の写真の2カラム。見出しも本文も縦書きで、本文は罫のあいだに1行ずつ収める
- 棚分類を「凪」「島影」「便り」「灯台」にし、通常のジャンル名を避ける。4つの棚を点線の航路でつなぐ
- 店主の日誌を港の掲示板のように短い文章で配置
- 予約や購入より、船便に合わせた来店情報を重視する。営業時間は、開店から閉店へ渡し船が渡る形で見せる
- 写真は4枚。船の来ていない島影 → 開いた古い本 → 朝の港町 → 海を渡る渡し船の順に、待つ時間が進む
- スマホのメニューは、縦書きの便箋が頭の帯の下から引き出される

## Tech

- Vanilla HTML / CSS / JS — single file (`index.html`)
- Google Fonts: Shippori Mincho, BIZ UDMincho, Zen Kaku Gothic New
- ビルドツール不要

## Local Development

```bash
open index.html
# または
python3 -m http.server 8080
```

## Install as a skill / スキルとして導入

This repo ships a cross-agent **`SKILL.md`** (open standard) usable by both Claude Code and Codex CLI as a design-reference skill. Link the repo into the agent's skills directory:

このリポジトリは Claude Code / Codex CLI 共通の **`SKILL.md`**（オープン標準）を同梱し、デザイン参照スキルとして使えます。

```bash
# Claude Code
ln -s "$(pwd)" ~/.claude/skills/design-seasidebookshop-minato
# Codex CLI
ln -s "$(pwd)" ~/.codex/skills/design-seasidebookshop-minato
```

Restart the agent; it is matched automatically by the skill's `description` (skill name: `design-seasidebookshop-minato`). / エージェント再起動後、`description` に基づき自動マッチします。

## Series

このサイトは **seaside bookshop design research series** の一作です。

## ライセンス

© 2026 torifo. All rights reserved.

無断での利用・改変・再配布はできません。

同梱の `SKILL.md` を手元のエージェントに読ませて、デザインの参考にすることはできます。

写真は Unsplash のもので、[Unsplash License](https://unsplash.com/license) に従います。
