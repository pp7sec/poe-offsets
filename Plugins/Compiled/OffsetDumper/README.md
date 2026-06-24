# OffsetDumper

ExileAPI plugin that dumps all PoE memory offsets to `offsets.json` for use with Python/pymem.

## How it works

1. Open PoE1 and enter the game (town or map)
2. Run `Loader.exe` (Run as Administrator)
3. Plugin auto-dumps all 149 GameOffsets structs + player/flask/buff snapshots
4. Popup confirms completion → ExileAPI closes automatically

## Output

`offsets.json` is saved next to this DLL. Contains:

- **structOffsets** — every struct from GameOffsets.dll with real runtime offsets
- **addresses** — live memory addresses (player, life, flasks, etc.)
- **playerSnapshot** — HP/Mana/ES/Position at dump time
- **flaskSnapshot** — flask charges for all equipped flasks
- **buffSnapshot** — active buffs with timer and charges

## Re-dump

Run again after each PoE patch — offsets change with game updates.

## Usage with pymem

```python
import pymem, json

with open("offsets.json") as f:
    offsets = json.load(f)

pm = pymem.Pymem("PathOfExile.exe")
# Use offsets["structOffsets"]["LifeComponentOffsets"]["Health"]["offset"] etc.
```
