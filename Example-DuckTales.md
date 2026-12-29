# Example: DuckTales Volume 1, Disc 1

**Answer: copy protection. The disc is fine.**

This disc fooled us. Our video check said "video damaged: Play all at 0:00", and two good reads gave different checksums.

## What we found

- **MakeMKV finished** and reported no read errors. It filled 3,328 sectors with the byte `EF`.
- **Two drives of the same model agreed.** Two Pioneer DVR-S21 drives gave the same checksum for the whole disc.
- **An older rip of another copy, made in an LG GH24NSC0, differed in 3,328 sectors.** All of them were between LBA 10048 and 13727, at the very start of the first video file. The rest of the disc, about 3.4 million sectors, was the same.
- **The bad sectors repeat:**

```
11024-11263   240 bad, then 16 good
11280-11519   240 bad, then 16 good
11536-11775   240 bad, then 16 good
...           the same every 256 sectors, up to 13567
```

- **You never see them.** Some are in no title at all. The rest are in a cell of "Play all" that is listed as 0 seconds long.
- **No sector was missing from the episodes.**

A scratch doesn't fail in blocks of exactly 240 sectors, ten times in a row.

## The confusing part

The LG got data from many sectors that the Pioneers couldn't read. So two good rips of this disc have different checksums. A different checksum doesn't mean a bad disc: look at *where* the difference is.

## Check it yourself

```
python3 protdetect.py --json ducktales.iso
python3 protdetect.py --lba ducktales.iso 10048 13727
```

The first command answers `bad-sector protection`, confidence `high`, `period` 256, `length` 240.
