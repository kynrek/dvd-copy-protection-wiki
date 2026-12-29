# Patterns

Protection is pressed into the disc on purpose, so it is regular. These are the patterns we have found in our own discs.

## 48 bad, 16 good

The same 64 sectors again and again:

```
48 bad, 16 good
48 bad, 16 good
48 bad, 16 good   ...
```

This was the most common one. On six discs it repeats exactly 46 times:

- *DuckTales* Volume 1 Discs 2 and 3, and Volume 2 Disc 3
- *Madagascar*
- *The Madagascar Penguins in a Christmas Caper*
- *The Muppet Christmas Carol*

*Madagascar* was widely reported as a RipGuard disc. The same layout on the others suggests the same system, but that is our guess.

## 240 bad, 16 good

The same idea with longer blocks:

```
240 bad, 16 good
240 bad, 16 good   ...
```

Found on *DuckTales* Volume 1 Disc 1, *DuckTales* Volume 2 Disc 1 and *The Greatest Game Ever Played*.

## Where they are

Usually at the start of a title's video file (`VTS_xx_1.VOB`), before the first real picture. They are in space no title uses, or in a cell that lasts 0 to 2 seconds.

## What your ISO shows

| In the ISO | What it means |
|---|---|
| Sectors full of the byte `EF` | MakeMKV couldn't read that sector |
| Sectors full of zeros | Another ripper skipped it, **or** the disc really is blank there |

The filler only says a sector wasn't read. It doesn't say why, so check the place and the pattern.

## Two good rips can have different checksums

One drive may get data from a protected sector where another gives up. The two ISOs then differ even though both are good. Check *where* they differ before you blame the disc. The [DuckTales example](Example-DuckTales.md) shows this.

## What damage looks like instead

No fixed block length, and no fixed gap. See [Types of damage](Damage-types.md).
