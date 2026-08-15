# Quest RPG - Brian's Journey (USA) — Decompilation

Disassembly of the Game Boy Color game **Quest RPG - Brian's Journey (USA)** (`Quest RPG - Brian's Journey (USA).gbc`), generated with [mgbdis v3.0](https://github.com/mattcurrie/mgbdis) and assembled with [RGBDS v1.0.3](https://rgbds.gbdev.io).

**Status: byte-identical rebuild.** Building this repo reproduces the original ROM exactly (MD5 `93ff3f6b4bfe0a138d8a8897899e8cb0`, 0 differing bytes) — including the pre-existing header-checksum quirk (`$E8` stored vs `$FF` computed).

## What's in the disassembly

- **128 banks** (`bank_000.asm` … `bank_07f.asm`), ~1.8M instruction lines, 12,815 labels
- **All dialogue rendered as strings** in banks `$14`–`$17` via `charmap.asm` (the game's text encoding)
- **Menu/UI strings** (bank `$06`) and **item names** (bank `$18`) as strings
- **91 graphics** extracted to `gfx/` as PNG (tilesets, sprites, title art)
- **WRAM map** (`wram.asm`) from the questgb project (player stats, joypad, RNG, map state, …)
- **Code/data separation** from a real playthrough (Beaten Dying Moon `.sym` merged in)

## The text encoding (verified by decoding 540 messages)

| Code range | Meaning |
|---|---|
| `$33`–`$4C` | `A`–`Z` |
| `$4D`–`$56` | `0`–`9` |
| `$69`–`$82` | `a`–`z` |
| `$84` | `.` (spell list) |
| `$86` | `,` |
| `$8F` | `!` |
| `$90` | `?` |
| `$91` | `-` |
| `$95`/`$96` | `«`/`»` (quote item names) |
| `$97` | space |
| `$9A` | `'` (apostrophe) |
| `$D3` | `.` (message end) |
| `$D4` | `!` |
| `$D9` | `:` (end of speaker name) |
| `$FD` | line break |
| `$FE` | page break (wait for button) |
| `$FF` | message end |
| `$F2`–`$FC` | script commands (give item, check item, choice, heal, …) |

`charmap.asm` is the rgbds character map; `text/charmap.json` is the machine-readable table.

### Text locations

- **Dialogue** — banks `$14`–`$17`, ~57 KB / 540 messages. Message format:
  `[$F7][$0B] <speaker-id-letter> <sub> <speaker-id-letter> <sub> <name> [$D9] [$97] <text…>`
  (continuation messages: `<id-letter> <sub> <name> [$D9] <text…>`); messages end with `$FF`.
  Speaker ids are sequential letters `N`…`Z`, then `0`… (lloyd, jeff, micah, gelus, …).
- **Item names** — bank `$18` @ `$5F10` ($F9-separated); item lists/descriptions @ `$4480`.
- **Menu/UI text** — bank `$06` @ `$3980` (items, wings, orbs, save prompts, HP/MP strings).
- Text is referenced from code via `$D139` (bank) + `$D13A` (pointer); the textbox engine is in bank 0 (`Jump_000_25d9` = main loop, `Jump_000_2918` = char renderer).

### Dialogue font: RECOVERED

The text engine loads glyphs from ROM bank `$22` @ `$6EC0` (char `$33`+'A' → tile 0) into VRAM `$8900` (textbox init `$2B1B`: base `$90`, font pointer `$0089`). **The glyph data at bank `$22` `$6EC0` is present in this dump** — earlier "zeroed" reports were wrong. The glyphs are rendered in `text/dialogue_font.png` (1bpp interpretation, 256 tiles; the exact byte order for the final 2-tone render is the one remaining detail).

## Building

```
cd disassembly
python build.py          # converts gfx PNGs, assembles, links, verifies MD5
```

`build.py` self-heals the mgbdis Windows path quirk (`gfx\` → `gfx/`), re-adds the
`wram.asm` include, and prints BYTE-IDENTICAL on success.

> The original ROM is **not included** in this repository (copyrighted material).
> The build works without it. To verify byte-identity, place your own dump of
> `Quest RPG - Brian's Journey (USA).gbc` at the repository root (or pass
> `--rom path/to/rom.gbc` to build.py) before building.

Linux/macOS: `make` in `disassembly/` works too (needs rgbds on PATH).

## Regenerating after annotation changes

1. Edit `Quest RPG - Brian's Journey (USA).sym` (label/block format documented in mgbdis's README)
2. `python tools/gen_text.py` — refreshes the `.text` annotations for the known text regions
3. `python tools/mgbdis/mgbdis.py "Quest RPG - Brian's Journey (USA).gbc" --output-dir disassembly --overwrite --character-map-path tools/charmap.asm`
4. `cd disassembly && python build.py` and re-check the MD5

## Map system (banks $05, $19, $1A, $25)

- **Map scripts** — bank `$05`: pointer tables at `$4E49` (maps 0-25) and `$4E7D` (specials), big-endian. Each script = a command stream (30 commands: warp, message, NPC placement, scripted movement, effects, flags, spirits). All 31 scripts decoded in `text/maps.txt` (`tools/mapscript.py` regenerates).
- **Messages per map** — bank `$05` @ `$7922` → per-map BE pointer tables → indices into the dialogue banks `$16`/`$17`.
- **Map headers/chunks** — each chunk: `[tileset][x][y][c55f][c562][c564]`; `c55f` → bank `$03` `$7B15` table → 12-byte structs `[tile_base][tileset bank/ptr][palette bank/ptr]`. Tilesets = 2bpp in bank `$19`, palettes in bank `$1A`, tilemaps = 1 byte/tile in bank `$25` (0x80-byte row stride).
- **Overworld** = special map `$3E` (bank `$02` @ `$9277`, chunk blocks; the other special maps `$9F`/`$3F` at `$A36F`/`$4678` via bank 5 `$4E7D`); map `$18`/`$19` = the intro house (script `$6CF1`/`$606D`, warp `08 00 c1` to map `$C1`). Renders: `text/town_map.png`, `text/special_9277.png` (overworld chunks).
- Full details in `text/map_system.txt`.

## Enemies (bank $08)

- **Name table** @ `$20D15`–`$21005`: **81 enemy names**, `$F9`-terminated, game-charmap encoded (merrow, bumbershoot, hell hound, …, tim, giant ant, dragon).
- **53 stat blocks** @ `$21002`+: 38-byte entries `[24-byte sprite data][HP][MP][ATK][DEF][SPD][EXP][GOLD]` — first five stats big-endian, EXP/GOLD little-endian. Entry 0 = dragon; entries map onto the name table in reverse (entry *i* → name 80−*i*). Full table with names in `text/enemies.txt` / `text/enemies.json`.
- **Battle message** (bank `$0D` @ `$34E20`, 0x168-byte textbox buffer, battle-font tile indices, copied to WRAM `$C74B`) — a **global static intro template** (diff-tested with enemy ids 0/1/2/52 — identical message), reading "SLIME.." per the partial battle-font map.
- Battle formations: bank `$04` @ `$4C37` (spiral (x,y) grid positions); encounter descriptor pointer at WRAM `$D5E3` → struct `$C5D7` (rates at +0x39, enemy id at +0x48); battle state machine + message/palette setup documented in `text/battle_engine.txt`.
- **Battle code flow** (banks 0/4/8/10): enemy load loop (bank 8 `$0271`, behavior table `$033D`), formation load (bank 4 `$4D0B`), turn scheduling (`$415B`), message/palette copy (bank 10) — full notes in `text/battle_code.txt`.
- **Save system** — 3 slots × 0x358 at `$A000`; checksum = 16-bit sum (hi first), validity re-checked at boot (`$C456` flags); load/save code bank 0 `$3C2C`/`$3C65`, save menu bank 6 (`$D376` sub-states) — see `text/save_code.txt`.
- **Dialogue speakers** — 269-name NPC roster extracted from the messages (`text/speakers.txt`): shannon, kiliac, epona, leonardo, leila, brian, flora, lavaar, colleen, dragon, beigis, cerius, morague, grand abbott, scottfort, bart, solvaring, chappy, mammon, lloyd, jeff, micah, gelus, … plus the credits block.
- **NPC system** — map-script NPC_GROUP entries  write into the per-map entity descriptors (bank 3, table bank 0 ); entity format, town/house examples in .
- **Bank classification** — full 128-bank survey (code/data/tiles/text/zero) in , with the grass-field tilemap render .
- **Palettes** — 70 GBC palette blocks decoded from bank  ( + ), plus the per-map message tables () structure in .
- **Music transcriptions** — all 16 tracks decoded (note freq table , C2-C7); battle arpeggios (songs 12-14), title theme (song 5/6), sound-id→track mapping in .
- **Event flags** — dialogue / flag indices and / item-command usage extracted from all 540 messages ().
- **Music/sound engine** — bank 1: NRx setup, music table  (16 songs) vs SFX table , data format ; observed sound ids in .
- **Stat growth** — no EXP levels; per-battle growth counters ( ATK: RNG 0-9 if ATK<25 else 0-1, +1 at 100;  MP: +6/enemy turn, maxMP+1 at 100), data-screen bonus columns, RUN command ( block) — .
- **Battle internals** (`text/battle_internals.txt`): battle init (bank 4, player-stat copies `$C5EE`/`$C5F6`, turn order `$C566`), formation selection (`$D502`/`$D503` → `$4C37`), encounter-group scan (bank 4 `$6B63` over the bank-3 entity descriptors), enemy AI (bank 10, RNG action selection, `$C5F2` attack power), damage-number display (`$4451`).
- **Fonts**: battle font = 2-tone VRAM tiles `$40`–`$71`; pause-menu fonts = 2-tone tiles `$30`–`$5F` + solid tiles `$D7`–`$FF` (item-screen VRAM captured during analysis).

## Save format (SRAM)

- 3 slots × `0x358` bytes at `$A000`: `[0x356 bytes player state][2-byte checksum]`.
- State = live copy of WRAM `$C100-$C455` (HP/MP, spirits, inventory, map id, position). Checksum = 16-bit sum of the state bytes (hi first). Empty slot = all `$FF`. Verified live (saved in-game, checksum matched). See `text/save_format.txt`.

- **Textbox script commands** — dialogue banks are byte streams executed by the bank-0 textbox engine: `$F2` effect, `$F3` heal, `$F4` event flag, `$F5` give item, `$F6` has-item jump, `$F7` flag jump (first-time-vs-repeat dialogue), `$F8` delay, `$F9`/`$FF` end, `$FA`/`$FB` fade, `$FC` yes/no choice, `$FD` line break, `$FE` page break — full reference in `text/textbox_commands.txt`.
- **Title screen** — bank 7 state machine (`$D51A`): attract screens, NEW GAME/CONTINUE menu (`$D51C` = save-present flag), new-game intro — see `text/title_items.txt`.
- **Items** — 15-item name table (bank `$18` @ `$1F10`, F9-separated), item-use code @ `$1FD1`, item data entries @ `$2526`, descriptions @ `$60480` — see `text/title_items.txt`.

## Editor-oriented assets

- `text/dialogue.txt` — all 540 messages with ROM offsets, human-readable
- `text/menus.txt` — menu strings and item names
- `text/maps.txt` — all 31 decoded map scripts
- `text/enemies.txt` / `text/enemies.json` — 81 enemy names + 53 stat blocks
- `text/map_system.txt` — map tables, chunk format, tileset/palette/tilemap locations
- `text/battle_engine.txt` — battle state machine, message/palette flow, font notes
- `text/battle_code.txt` — battle subsystem routine map (banks 0/4/8/10)
- `text/textbox_commands.txt` — dialogue script command reference (F2-FC, char ranges)
- `text/title_items.txt` — title state machine + item tables
- `text/save_format.txt` — SRAM layout and checksum
- `text/map.json` — machine-readable `{bank, offset, rom, length, text}` for tooling
- `text/charmap.json` — encoding table
- `text/town_map.png` / `text/town_zoom.png` — Melrode tilemap renders (bank `$25`, indexed colors; `tools/render_maps.py` regenerates; overworld tilemap candidates `text/cand_*.png`)
- `tools/textdump.py` / `tools/mapscript.py` / `tools/extract_assets.py` / `tools/render_maps.py` — regenerate the above

A ROM editor can use `map.json` offsets to patch text directly; `charmap.json` maps
bytes ↔ characters. Note the font situation above if the editor renders previews.

## Tools used

- [mgbdis v3.0](https://github.com/mattcurrie/mgbdis) — disassembler (RGBDS output)
- [RGBDS v1.0.3](https://rgbds.gbdev.io) — assembler
- [PyBoy](https://github.com/Baekalfen/PyBoy) — headless emulation for dynamic analysis (VRAM/WRAM dumps)
- [questgb](https://github.com/EltaleLibrarian/questgb) — earlier decomp project; its gameplay-derived `.sym`, `wram.asm`, and save file are merged in
- Mesen 2.1.1 (`tools_mesen/`) — GUI emulator for visual verification
