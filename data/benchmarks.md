# FloraSolver Layout Benchmarks (Poisson-Binomial Spawn Model)

> Try your own inventory or drag flowers live on **[XBGD.fun Flower Planner](https://xbgd.fun/flowers/)**
> Deep dive: **[Why Infinite Diamond / Packed Grids Lose Yield](https://xbgd.fun/en/guides/diamond-vs-optimal/)**

## Same 21 Gold-Breeding Flowers: Optimal Spaced Bed vs Packed 7×3 Grid

| Layout | Expected Gold / Cycle | Active Spawn Slots | Blocked Plants |
| --- | ---: | ---: | ---: |
| **Optimal Spaced Bed (12×3)** | **2.87** | 48 | 0 |
| Packed 7×3 Grid | 1.18 | 24 | 5 |

*Model basis: 8% independent spawn chance per valid adjacent parent pair per cycle, orthogonal spawn priority over diagonal, exact Poisson-binomial empty-slot collision.*
