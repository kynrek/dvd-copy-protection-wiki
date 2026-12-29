# Disc list

Discs where we found copy protection that can look like damage. These are US (region 1) discs. Other releases of the same film can be different.

**Bad sectors** are the ones MakeMKV couldn't read and filled in. In every disc in the first table, at least one block pattern repeats and the first bad area is outside the film. The counts can also include some real damage further in.

## Repeating bad blocks

| Disc | Disc label | Pattern | Bad sectors |
|---|---|---|---|
| *DuckTales* Volume 1, Disc 1 | `DUCKTALES_VOLUME_1` | 240 in 256 | 3,328 |
| *DuckTales* Volume 1, Disc 2 | `DUCKTALES_VOLUME_1` | 48 in 64 | 2,774 |
| *DuckTales* Volume 1, Disc 3 | `DUCKTALES_VOLUME_1` | 48 in 64 | 2,771 |
| *DuckTales* Volume 2, Disc 1 | `DUCKTALES_VOLUME_2` | 240 in 256 | 3,341 |
| *DuckTales* Volume 2, Disc 3 | `DUCKTALES_VOLUME_2` | 48 in 64 | 2,785 |
| *DuckTales* Volume 4, Disc 1 | `DT40NNW1` | 48 in 64, and 99 titles | 30,948 |
| *DuckTales* Volume 4, Disc 2 | `DT40NNW2` | 48 in 64, and 99 titles | 44,234 |
| *DuckTales* Volume 4, Disc 3 | `DT40NNW3` | 48 in 64, and 99 titles | 13,842 |
| *The Greatest Game Ever Played* (widescreen) | `GGE0NNW1` | 240 in 256 | 3,344 |
| *Madagascar* (full screen) | `MADAGASCAR` | 48 in 64 | 2,777 |
| *The Madagascar Penguins in a Christmas Caper* | `CHRISTMAS_CAPER` | 48 in 64 | 6,125 |
| *The Muppet Christmas Carol* | `MUPPET_US` | 48 in 64 | 6,106 |
| *One Piece* Season 2, First Voyage, Disc 1 | `ONEPIECE_S2_P1_D1` | 48 in 64 | 23,595 |
| *One Piece* Season 2, First Voyage, Disc 2 | `ONEPIECE_S2_P1_D2` | 48 in 64 | 22,176 |

## Probably protected

The signs are weaker, or don't fit a pattern we know well.

| Disc | Disc label | What we saw |
|---|---|---|
| *Transformers: Revenge of the Fallen*, Disc 1 | `TRANSFORMERS2_D1_VANILLA` | 99 titles, 704 bad sectors |
| *Pinocchio* (full screen), Disc 1 | `PNP0NNW1` | 96 bad sectors outside the film |
| *The Pursuit of Happyness* | `PURSUIT_OF_HAPPYNESS__THE` | 34,320 bad sectors, some in very long blocks. Some are inside a title, so part of it could be damage |

A disc that isn't listed can still be protected. [Check it](How-to-check.md), then [add it](CONTRIBUTING.md).
