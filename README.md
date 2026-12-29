# DVD copy protection or disc damage?

Some DVDs were made with sectors that are meant to fail. Your drive reports them with the same errors as a scratched or rotting disc. This wiki helps you tell which one you have, so you don't throw away or polish a good disc.

**The error message can't tell you. Where the bad sectors are, and what pattern they make, usually can.**

## Quick answer

| Check | Copy protection | Damage |
|---|---|---|
| Where are the bad sectors? | In places a player doesn't show: unused space, cells of 0 to 2 seconds, fake titles | Anywhere, including the middle of the film |
| What pattern do they make? | Often neat blocks that repeat, such as 48 bad sectors in every 64 | Scattered, or a rough zone |
| Read it again in the same drive | The same sectors fail | Often different sectors fail |
| Read it in another brand of drive | The bad area is in the same place | Dirt and scratches: often a different place. Disc rot: the same zone, but different sectors |
| Clean the disc | No change | Dirt improves. Disc rot does not |
| Play the film at that point | Plays normally | Freezes, skips or shows blocks |

Don't decide from one row. **The first row matters most:** if the bad sectors are in the part of the film you watch, treat it as damage until you have shown otherwise.

## Pages

| Page | What it answers |
|---|---|
| [How to check a disc](How-to-check.md) | What do I do, step by step? |
| [Patterns](Patterns.md) | What does protection look like in the sectors? |
| [Error messages](Error-messages.md) | What does this error mean? |
| [Types of protection](Protection-types.md) | What are CSS, ARccOS, RipGuard and 99-title discs? |
| [Types of damage](Damage-types.md) | What do dirt, scratches and disc rot look like? |
| [Disc list](Disc-list.md) | Is my disc a known one? |
| [Example: DuckTales](Example-DuckTales.md) | A good disc that looked damaged |
| [Example: Blade Runner](Example-Blade-Runner.md) | A disc that looks truly damaged |

## The tool

[`protdetect.py`](protdetect.py) checks an ISO for known patterns. It needs only Python 3, and it only reads the ISO.

```
python3 protdetect.py --json disc.iso
```

## What this wiki is for

It is about recognising protection, not removing it. There are no keys here and no instructions for getting around protection.

Most of it comes from checking one collection of several hundred DVDs, so it is not complete. Corrections and new discs are welcome: see [how to add one](CONTRIBUTING.md).
