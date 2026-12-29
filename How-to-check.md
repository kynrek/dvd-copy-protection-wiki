# How to check a disc

You need an ISO of the disc and [`protdetect.py`](protdetect.py).

## 1. Look for known patterns

```
python3 protdetect.py --json disc.iso
```

Look at `verdicts` near the end. A clear case says `bad-sector protection` with confidence `high`, and gives a `period` and a `length`, such as 256 and 240.

This takes a few seconds for an ISO on a local disk. On a network share it can take minutes.

## 2. Find out what a bad sector belongs to

Use the sector number (LBA) from your ripper's error message. If you have a byte offset instead, divide it by 2048.

```
python3 protdetect.py --lba disc.iso 10048 13727
```

| It says | It means |
|---|---|
| `NOT in any cell any PGC plays` | No title uses this sector, so you will never see it |
| A cell of 0 to 2 seconds | Probably a dummy cell. Check the pattern too |
| A cell that is minutes long | This is the film itself. Suspect damage |

## 3. Read the disc again

Use another brand of drive if you can. Compare **which** sectors failed, not just how many.

- **Same neat blocks:** protection.
- **Different places each time:** dirt or the drive.
- **Same zone, different sectors in it:** probably rot or a pressing fault.

## 4. Play that point in the film

Play it from the disc and from the ISO. Protection plays normally. Damage breaks the picture at the same time in the film.

## Decide

Go down this list and stop at the first match:

1. **The error is about encryption** (`SCRAMBLED SECTOR`, `KEY`, `REGION`): not damage. See [Error messages](Error-messages.md).
2. **Bad sectors are outside the film, and they repeat in neat blocks or are the same in two brands of drive:** copy protection.
3. **The "damage" is in the first seconds of one of dozens of similar titles:** probably a fake title.
4. **Bad sectors are inside the film, and two drives fail in the same zone:** real damage.
5. **The failures move around, or one drive reads it cleanly:** dirt or the drive. The disc is probably fine.
6. **None of these:** unknown. Read it once more in another brand of drive.

Don't polish a disc before you know. Polishing removes plastic for good, and it can't fix copy protection or disc rot.
