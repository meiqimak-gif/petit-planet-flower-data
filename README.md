# Petit Planet Flower Breeding Data & Benchmarks (XBGD.fun)

**星布谷地（Petit Planet）全花卉杂交配方数据与排阵实测基准**

[![Live Calculator](https://img.shields.io/badge/Live%20Calculator-XBGD.fun%2Fflowers-1a574c?style=for-the-badge)](https://xbgd.fun/flowers/)
[![Guides](https://img.shields.io/badge/5--Language%20Guides-XBGD.fun%2Fguides-c7912b?style=for-the-badge)](https://xbgd.fun/en/guides/)
[![Discord](https://img.shields.io/badge/Discord-XBGD.fun-5865F2?style=for-the-badge)](https://discord.gg/k4YTF8pgXb)

Open reference dataset for **Petit Planet / 星布谷地 / プチプラネット / 별빛 계곡** flower cross-breeding: **14 flower families**, **93 color variants**, **all 7 gold flower multi-generation paths**, and real **Poisson-binomial layout yield benchmarks**.

- **Free Web Calculator (No Login, 100% Local Browser)**: https://xbgd.fun/flowers/
  - Screenshot bag OCR (runs locally, zero image upload)
  - Optimal multi-bed layout solver + live drag-and-drop free layout editor
  - Supports **English, 简体中文, 繁體中文, 日本語, 한국어**
- **Multilingual Guides**:
  - [English Guides](https://xbgd.fun/en/guides/) · [简体中文攻略](https://xbgd.fun/guides/) · [繁體中文攻略](https://xbgd.fun/zh-tw/guides/) · [日本語ガイド](https://xbgd.fun/ja/guides/) · [한국어 공략](https://xbgd.fun/ko/guides/)

## Quick Benchmark: Why Spaced Beds Beat Packed Grids

Using the exact same **21 gold-breeding flowers**, a packed `7×3` block averages only **1.18 gold/cycle** (5 blocked plants), while an optimal spaced `12×3` layout averages **2.87 gold/cycle** (0 blocked). See [`data/benchmarks.md`](data/benchmarks.md) or test live at [xbgd.fun/flowers](https://xbgd.fun/flowers/).

## All 14 Flower Families (93 Variants)

| Family (EN) | 花系 (中文) | Colors | Recipes | Max Tier |
| --- | --- | ---: | ---: | --- |
| [Lily](https://xbgd.fun/en/guides/flower-recipes/lily/) | [百合](https://xbgd.fun/guides/flower-recipes/lily/) | 6 | 3 | Purple |
| [Daisy](https://xbgd.fun/en/guides/flower-recipes/daisy/) | [雏菊](https://xbgd.fun/guides/flower-recipes/daisy/) | 6 | 3 | Purple |
| [Mooncycle Rose](https://xbgd.fun/en/guides/flower-recipes/moon-rose/) | [月季](https://xbgd.fun/guides/flower-recipes/moon-rose/) | 6 | 3 | Purple |
| [Petunia](https://xbgd.fun/en/guides/flower-recipes/petunia/) | [矮牵牛](https://xbgd.fun/guides/flower-recipes/petunia/) | 6 | 0 | Purple |
| [Winter Adonis](https://xbgd.fun/en/guides/flower-recipes/winter-adonis/) | [冰凌花](https://xbgd.fun/guides/flower-recipes/winter-adonis/) | 7 | 4 | Gold |
| [Agapanthus](https://xbgd.fun/en/guides/flower-recipes/agapanthus/) | [百子莲](https://xbgd.fun/guides/flower-recipes/agapanthus/) | 7 | 4 | Purple |
| [King Protea](https://xbgd.fun/en/guides/flower-recipes/king-protea/) | [帝王花](https://xbgd.fun/guides/flower-recipes/king-protea/) | 6 | 3 | Purple |
| [Bellflower](https://xbgd.fun/en/guides/flower-recipes/bellflower/) | [风铃草](https://xbgd.fun/guides/flower-recipes/bellflower/) | 7 | 4 | Gold |
| [Canna](https://xbgd.fun/en/guides/flower-recipes/canna/) | [美人蕉](https://xbgd.fun/guides/flower-recipes/canna/) | 7 | 4 | Gold |
| [Dwarf Dahlia](https://xbgd.fun/en/guides/flower-recipes/dahlia/) | [小丽花](https://xbgd.fun/guides/flower-recipes/dahlia/) | 7 | 4 | Purple |
| [Sunflower](https://xbgd.fun/en/guides/flower-recipes/sunflower/) | [向日葵](https://xbgd.fun/guides/flower-recipes/sunflower/) | 6 | 3 | Purple |
| [Amaryllis](https://xbgd.fun/en/guides/flower-recipes/amaryllis/) | [朱顶红](https://xbgd.fun/guides/flower-recipes/amaryllis/) | 6 | 3 | Purple |
| [Stock](https://xbgd.fun/en/guides/flower-recipes/violet/) | [紫罗兰](https://xbgd.fun/guides/flower-recipes/violet/) | 8 | 5 | Gold |
| [Moss Rose](https://xbgd.fun/en/guides/flower-recipes/portulaca/) | [大花马齿苋](https://xbgd.fun/guides/flower-recipes/portulaca/) | 8 | 5 | Gold |

## Repository Contents

- [`data/flowers-catalog.json`](data/flowers-catalog.json) — Structured 5-language dataset of all 14 families, 93 color variants, shop flags, and verified cross-breeding recipes
- [`data/gold-flowers.md`](data/gold-flowers.md) — Step-by-step breeding paths for all 7 gold flowers
- [`data/benchmarks.md`](data/benchmarks.md) — Real FloraSolver spawn-slot competition benchmarks

## Community & Feedback

- **Discord**: https://discord.gg/k4YTF8pgXb
- **QQ Group (国内玩家群)**: `1130662130`
- **Community Hub**: https://xbgd.fun/community/

## License

Data and documentation in this repository are licensed under [CC-BY-4.0](LICENSE) with attribution to [XBGD.fun](https://xbgd.fun/flowers/).
