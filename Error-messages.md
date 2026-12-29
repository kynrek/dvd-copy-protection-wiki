# Error messages

## These can be protection or damage

| Message | Code |
|---|---|
| `MEDIUM ERROR: L-EC UNCORRECTABLE ERROR` | 03/11/05 |
| `MEDIUM ERROR: UNRECOVERED READ ERROR` | 03/11/00 |
| Windows: `Data error (cyclic redundancy check)` | |

The drive only knows that it couldn't read the sector. [Check the place and the pattern](How-to-check.md).

## These are about encryption, not damage

| Message | Code | What it means |
|---|---|---|
| `READ OF SCRAMBLED SECTOR WITHOUT AUTHENTICATION` | 05/6F/03 | The drive won't hand over encrypted data yet. Load the disc again |
| `COPY PROTECTION KEY EXCHANGE FAILURE` | 05/6F/00 to 02 | The drive and program didn't agree on a key |
| Region mismatch | 05/6F/04 | The disc is for another region than the drive |
| Windows: `the sector is encrypted` | | The same kind of refusal |

Never count these as bad sectors.

## MakeMKV messages that hint at protection

- `Fake cells occupy N% of the title`
- `CellWalk algorithm failed (structure protection is too tough?)`
- `Cells ... were skipped due to cell commands (structure protection?)`
- `Calculated BUP offset for VTS #N does not match one in IFO header`

**The BUP offset message proves nothing by itself.** Badly made discs without protection give it too.

## This one is usually damage or the drive

`NO SEEK COMPLETE` means the drive couldn't find its place on the disc.
