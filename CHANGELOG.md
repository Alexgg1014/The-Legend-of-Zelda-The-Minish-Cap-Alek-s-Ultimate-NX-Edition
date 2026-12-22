# Changelog

## v2.0.4 - randomizer capacity items, cartridge save layout

### Fixed

- **Randomizer seeds without Bomb Bags or Wallets** (issue #25): the `.logic`
  parser dropped empty directive fields, so the start-capacity dropdowns
  defaulted to a label and the logic took those items as owned. Seeds from
  2.0.0 - 2.0.3 still regenerate identically and get the missing items on load.
- **Dog food** is awarded as the quest item instead of an empty Bottle.
- **Stockwell's shelves** follow their randomizer check, not the inventory.
- **Save layout** (issue #19): `flags`, `dungeonKeys`, `dungeonItems` and
  `dungeonWarps` were one byte early (0x25B instead of 0x25C). Old slots and
  autosaves are converted on load; the original file is kept as
  `tmc.sav.pre-2.0.4`. Older versions misread converted saves.

## v2.0.3 - Leever crash

### Fixed

- **DataAbort in `Leever_Move`** (GBAtemp crash log, v2.0.2): when
  `sub_08049FDC` finds no target, `gEnemyTarget` stays NULL, but the steering
  code still passed it to `sub_0800132C`. The GBA reads the BIOS there; the
  port aborts. No steering update without a target.

## v2.0.2 - enemy, town and widescreen fixes

### Fixed

- **Scissors Beetle idle** (issue #23): `MandiblesProjectileEntity` lacked the
  +4 `Enemy` pad, so beetle and mandibles cross-wrote `unk_80`/`unk_82`. Same
  class padded in DirtBall (Pesto), BallAndChain, GyorgTail and
  OctorokBossProjectile.
- **Moldorm stretched across rooms**: the segment ring at `&unk_7c.split` sits
  inside the 8-byte pointer union; init now fills all 8 bytes.
- **Daze stars stay**: `GenericConfused` read `Entity::child` instead of
  `Enemy::child`.
- **Town NPCs/clothes/doors vanish** (#23, #24): `gArea.filler6` aliases
  `gUnk_020342F8` on GBA; `sub_0806F364`/`InitRoom` now clear the real bitmap.
- **Kinstone waterfalls not enterable** (#24): `kinstone.c` type 9 wrote
  MiscManager x/y through Entity offsets.
- **Widescreen windows end at x=240** (#24): ViruaPPU treats `WINxH` right
  edge 0xF0 as the frame's right edge (`viruappu-ws-window-edge.patch`).

## v2.0.1 - pause menu in widescreen, Definitive Edition options

### Fixed

- **Pause menu shifted with a smeared R tab** in widescreen. The area-change
  fade hold added in 2.0.0 (`Port_Widescreen_PresentWidth` keeps the last wide
  width while `gRoomControls.width == 0`) also triggered inside subtasks:
  `Subtask_Init` clears `gRoomControls`, so the whole pause menu was presented
  at 284 with column 239 repeated. No hold while `gMain.substate ==
  GAMEMAIN_SUBTASK`.

### New

- Five QUALITY OF LIFE toggles after the Minish Cap Definitive Edition romhack
  (issue #22), off by default (`REBORN_FEAT_*`, not in the default mask): fairy
  charms 5 min (`charmTimer`), fairies heal 12 hearts (caught `ITEM_FAIRY`,
  bottled, auto-revive), `ITEM_SHELLS` drops x5, `ITEM_SHELLS30` x10 in
  Stockwell's shop only, figurine capsule skips its drop/crack animation.

## v2.0.0 - randomizer (beta), Dual widescreen, volume, cheats

### New

- **Randomizer (Beta).** Core from Project Picori `bd06a639` (GPL-3.0) in
  `port/rando/`; `default.logic` embedded and SHA-256 pinned. The mode is chosen
  when a new file is named. Each randomizer save carries an 84-byte block in
  `SaveFile.filler4ac` (magic `RNV2`, seed identity, binding hash, collected
  bitmap, CRC) and a write-once manifest `rando/<id>.tmcr`; activation
  regenerates the seed and requires an identical placement, otherwise the file
  shows an error and never starts as vanilla (the 3DS port's issue #42 class).
  Every generated seed passes an independent beatability check; corpus
  24,000/24,000 across all presets. Presets Standard / Keysanity / Entrances /
  Keys+Entrances, pools Balanced / Reduced / Plentiful, Extra checks.
  RetroAchievements idle on randomizer saves.
- Randomizer start: the post-intro start left `global_progress` at 1, so Hyrule
  Town redirected to the festival town with a frozen cast; ported Picori's three
  `roomInit` hunks, gated on the randomizer.
- Ammo without its container (bombs before the bag, arrows before the bow) is
  handed out as rupees of similar worth (`Rando_SetAwardFilter`).
- Panel: RANDOMIZER page (tracker, Ezlo's notes, spoiler, cosmetics,
  diagnostic); music / effects volume applied per m4a player (BGM ids 1-99);
  Ezlo / NPC voice and low-health mutes (after Picori `port_audio_mute`);
  cheats page (`port_cheats.c`, applied on the game thread); autosave interval;
  stick dead zone; Minus reopens the last tab in Normal mode.
- Widescreen in DUAL at 2X: `Port_DisplayLayout_DualMaxViewWidth`.

### Fixed

- **OBJ window** (attr0 mode 2) implemented in the PPU (`viruappu-obj-window.patch`):
  `litArea.c` light circles drew as a white blob.
- **Stairs occlusion** regressed in 1.4.14: the donor sweep took the 3DS
  `object70.c` hunk (priority 2); reverted to priority 3 + priority propagation.
- **Widescreen:** adjacent-room scrolls and area-change fades keep the wide
  view; the Minish Woods light rays (45-degree stripe texture, not seamless at
  256 px) continue diagonally past x=240 (`viruappu-ws-diag-overlay.patch`).
- Missing-return UB where GBA relied on r0: `lockedDoor.c sub_080837B0`,
  `enterPortalSubtask.c sub_0804AD18`, `kinstoneMenu.c sub_080A4418`,
  `playerItemUtils.c sub_080A7CFC`.
- Spanish `¿` rendered upside down (bank-2 glyph resolution).

## v1.5.1 - crash fixes, Castor Wilds lily pads, Royal Valley light

### Fixed

- **Crash near a townsperson in Percy's house** (Data Abort, `far=0x6`, in
  `sub_080784E4`). `townsperson.c:sub_08061FB0` sets the NPC's `hitbox` to NULL from
  a script and the NPC stays an interaction candidate; the check then read
  `&hitbox->width`. On GBA that is a BIOS read, here it faults. A candidate whose
  entity has no hitbox is skipped (a zero-width box could never match anyway).
- **Crash when duplicating Link** (Data Abort, `far=0` in
  `CalculateEntityTileCollisions`, report by @digdat0). A `PlayerClone` in its
  init action has no hitbox yet, while `button.c:sub_08081FF8` pushes every
  clone through `sub_080044AE`. The routine now returns with `collisions = 0` on a
  NULL hitbox. `SurfaceAction_CloneTile` also initialises `n`, which indexes
  `gPlayerClones[3]`. Fixed from the log, not reproduced.
- **Castor Wilds small lily pads (type2 0x80-0x82) never moved**
  (@digdat0). `gLilypadRails` was a zeroed `void*[32]` stub; on GBA it is three
  ROM pointers. The three rail scripts (`gUnk_080FEDA4`, `gUnk_080FEDDA`,
  `gUnk_080FEDF8`) are now static arrays. The kinstone fusion code reads the same
  table.
- **Royal Valley stayed dark without the lantern** (@digdat0).
  `MiscManager_Type7` walks `gUnk_08108354` until `x == 0xFFFF`, but the
  terminator was a separate `const u32` that only followed the array on GBA. The
  Switch image places other rodata right after it, so the loop kept reading
  bogus "regions" and overwrote the light level. The terminator is an element of
  the array now. Not visible on PC, where the layout differs.

## v1.5.0 - completable end to end, in-game shortcut HUD

First release confirmed completable from the beginning through the final
credits on Nintendo Switch hardware. The final sequence and the credits were
played through end to end by @mnavarretem86, whose reports (and save) drove
the 1.4.18 and 1.5.0 ending fixes.

### Fixed

- **The credits crashed the moment they started** (`MisalignedPC`,
  `080a36c1080a3609`). The staff roll's two handler tables
  (`gUnk_08127D00`, `gUnk_08127D10`) come out of `data_const_stubs.c` as raw ROM
  bytes - 32-bit GBA code pointers - and were indexed as native function-pointer
  arrays, so on a 64-bit host two adjacent GBA addresses fused into one invalid
  pc. PC_PORT now uses native tables of the real `StaffrollTask_*` handlers.
- **Shortcuts (X / Y / ZL / ZR) fired items the current save does not own.**
  `tmc.softslots` is shared by every save file. Assignments now resolve through
  the inventory; upgrade pairs (bombs / remote bombs, bow / light arrows,
  boomerangs, shields, lantern off / on) resolve to whichever member the save
  holds, so an upgrade or a lit lantern does not strand a slot. The raw value is
  kept, so menus still edit what was picked. (Adapted from Picori 8a392aa7.)
- **`ItemInit` indexed `gPlayerItemDefinitions[this->id]` before any bounds
  check.** The same check and `PLAYER_ITEM_BAD_ID` record that `ItemUpdate`
  already had now sit at the top of `ItemInit`, and `ItemUpdate` stops once the
  entity is gone. (Picori a8ad0e74's idea, kept because this tree has no ROM
  loader rework.)
- **Widescreen: a seam on the room's top row under negative screen shake.**
  Near the room top the native fill duplicates map row 0 into the padding row;
  `ShadowPopulate` blanked it. (Picori c8bfe78a.)

### Added

- **In-game HUD for the X / Y / ZL / ZR shortcuts.** One `UIElement` per slot
  along the bottom-left (ZL X Y ZR): the equipped item's icon, ammo counts
  included, on a button badge in the HUD's own style. A slot with nothing the
  save owns draws nothing. The cells slide away with the HUD hide flags and
  while a text box is open, like A and B. The HUD's own VRAM block is full, so
  the cells borrow the last four gfx slots (tiles 0x3C0..0x3FF) and draw only
  while the engine reports them free. **SETTINGS -> DISPLAY -> SHORTCUT HUD**
  (`softslot_hud` in `config.json`): FULL (default), ICONS or OFF (vanilla HUD).
  Badge art by lbsbezerra.
- **Thanks pages at the end of the credits** for mnavarretem86 and lbsbezerra
  (English, Spanish or Portuguese by the port language) and a closing page with
  the Alek's Ultimate title. The retail credits table is not edited: a copy with
  the new entries is built when the staff roll starts, and the original is used
  as is if its end entry cannot be found.

### Desktop build (not shipped)

- The upstream update popup is now opt-in (`TMC_UPDATE_CHECK=1`).
- `STAFFROLL` script command starts the credits for scripted runs.
- `CREDITS_TEST=1` Switch build option (QA only, off by default) starts the
  credits shortly after a save is entered.

## v1.4.18 - Vaati Reborn skipped, Vaati Transfigured looping

### Fixed

- **The Dark Hyrule Castle final battle skipped phase 1 and looped phase 2**
  (issue #15). `VaatiRebornEnemyType0PreAction` carries a PC_PORT-only guard
  (`unk_86 > 2` -> `action = 7`) for phase-3 bosses restored from an old
  quick/autosave, and it ran from the entity's first frame. The boss spawns
  with the room and stays in action 0 until `script_Vaati1Intro` sets room
  flag 0; only then does `Action0` zero `unk_86`. Until then the field is
  whatever the recycled slot held - measured in the repro: `unk_86=56`,
  `unk_80=168` on the first tick. Room flag 1 is what
  `script_CutsceneOrchestratorV1Defeated` waits for, so the misfire warps the
  player into Vaati Transfigured with the intro unfinished (local flag 0x78
  never set); coming back with 0x7b set, the pre-action reaches action 7
  before `Action0` can run its `CheckLocalFlag(0x7b) -> DeleteThisEntity()`,
  so it dies again and warps again. Gated on `super->action != 0`: a restored
  zombie is mid-combat (action 1..6), never 0.

## v1.4.17 - the pause-menu assignment no longer touches A and B

### Fixed

- **A soft-slot press inside the inventory assigned *and* equipped.**
  `Port_SoftSlots_Update` lets a slot with an item go active, and an active
  slot forces `B_BUTTON` in `port_bios.c` so the engine spawns the item
  through its own B dispatch. With the pause screen open that forced B lands
  on `case B_BUTTON:` in `PauseMenu_ItemMenu_Update`, so the same press that
  1.4.16 turned into "put this on X" also ran `ForceEquipItem(item, SLOT_B)`.
  `ForceEquipItem` writes *both* slots when the other one already holds an
  item with the same menu slot, which is why pressing X on the equipped sword
  swapped A and B rather than only overwriting B. Slots held while the menu is
  up are now latched as consumed until released, so the press only assigns,
  and closing the menu with the button still down does not fire the item.

## v1.4.16 - assign items to X / Y / ZL / ZR from the pause menu

### Added

- **The pause screen's inventory now assigns to the extra buttons** (issue #13,
  lbsbezerra). Highlighting an item and pressing X, Y, ZL or ZR writes that
  slot, mirroring vanilla's A/B equip and using the same assignment the second
  screen's ITEMS tab writes, so the two views agree. `port_softslots` gains
  `Port_SoftSlots_RawEdge()`: the in-game dispatch ignores a slot with no item,
  which is exactly the case the menu must accept to fill an empty slot.
- Not done from the same request: drawing X/Y/ZL/ZR in the in-game HUD. That
  HUD is the GBA's own tile-built HUD, already re-anchored for widescreen, so
  it needs artwork and render work rather than a hook.

## v1.4.15 - four-cannon puzzle

### Fixed

- **The Dark Hyrule Castle four-cannon puzzle only destroyed two statues**
  (issue #14). `sub_080AB634` reaches the statues through
  `(Entity**)&this->parent->zVelocity`, which on GBA *is*
  `AngryStatueManager::field_0x20[4]` (Manager is 0x20 bytes, first member at
  +0x20 == `Entity::zVelocity`). Measured here: `zVelocity` is at +0x28 and
  `field_0x20` at +0x38, so the window starts 0x10 early and covers
  [+0x28, +0x30, +0x38, +0x40] - two manager fields, then `field_0x20[0]` and
  `[1]`. Only the first two statues can ever match, which is the reported "only
  the two on the left"; a non-NULL value spliced into the first two slots could
  also fault inside `IsColliding`. Index the real array, NULL-guard the parent,
  and stop `AngryStatue` from touching a parent that is already gone. Same
  family as the 1.4.6 `AngryStatueManager` fixes.

## v1.4.14 — dojo light-manager crash, donor sweep round 2

### Fixed

- **Entering a dojo with the room light already off crashed** (found in
  regression testing, not reported). `sub_0805BB74` calls `LightManager_Main`
  directly, outside the entity update loop, so `gUpdateContext.current_entity`
  is not that manager — it is whatever ran last, or NULL at room load — and
  `DeleteThisEntity()` deleted that instead, faulting on NULL. The manager now
  deletes itself in that path, and `DeleteEntityAny` ignores a NULL argument.

### Changed

- **Donor sweep round 2: `#ifdef PC_PORT` guards ported into 24 more entity
  files** (Vaati's remaining parts, `madderpillar`, `scissorsBeetle`,
  `spinyBeetle`, `rupeeLike`, `octorokBossObject`, `object70`, `flame`,
  `lightDoor`, `cutsceneMiscObject`, `crenelBeanSprout`, `houseDoorExterior`
  and six managers), on top of the Vaati arenas in 1.4.13. Preventive: none of
  these paths has been reproduced here, and the 12-scene screenshot set is
  pixel-identical to 1.4.13.
- **Not taken**, because they depend on donor-only machinery (their
  `ENTITY_REF_*`/`MB74_SET` macro layer, `Port_GetPairedFusionTextData`,
  `Port_ReadActiveRomPtrTable`, a `flag2` field, `port_tts.h`) or fail our
  layout asserts: `mazaalHead`/`Macro`/`Bracelet`, `moldorm`, `gleerok`,
  `peahat`/`bombPeahat`, `spearMoblin`, `wizzrobeWind`, `lightableSwitch`, the
  levers, the fusion-text NPCs and the gust jar. Each needs its own port.

## v1.4.13 — Vaati hardening pass

### Changed

- **Ported the donor port's `PC_PORT` guards for the three Vaati arenas**
  (`vaatiWrath`, `vaatiArm`, `vaatiTransfigured`, `vaatiEyesMacro`,
  `vaatiProjectile`, `vaatiAppearingManager`). The 1.4.9 Gyorg sweep only
  diffed the files the crash log named, which is why `gyorgFemaleEye` kept its
  bug until #12; auditing the whole donor tree the same way shows Vaati had 26
  guards we had none of. The substantive ones: two raw heap walks in
  `vaatiArm.c` (`myHeap + 0x18 + 0x10*i` and `+ 0x28 + 0x10*i`) assume
  `VaatiArm_HeapStruct`'s six leading pointers take 0x18 bytes — they take 0x30
  here, so the walk lands in the pointer array and `((u16*)ptr)[2] = 0`
  clobbers `entities[3]` (same class as the `gyorgMale` slot clear fixed in
  1.4.9); the rest guard unchecked `CreateObject`/`CreateEnemy` results and
  parent pointers that outlive the part they point at. `entity.c` gains
  `Port_IsValidEntityAddr`, which those guards need because a deleted entity's
  slot returns to the pool and a stale pointer is not NULL.
- Preventive, not a verified fix: no Vaati crash has been reported or
  reproduced here, and the arenas behave identically before and after.

## v1.4.12 — Gyorg Pair final-phase crash

### Fixed

- **The Gyorg Pair fight crashed in its final phase when hitting the exposed
  eyes** (issue #12, Data Abort at far=0x4D). Both males clear their own
  `GyorgHeap` slot the frame they finish dying (`sub_08047D24`), so in the last
  phase `male1` and `male2` are both NULL and the eye's male lookup
  (`gyorgFemaleEye.c`) read `tmp->base.health` through NULL — 0x4d is the
  health offset in the port's enemy view, matching the reported fault address.
  A gone male means defeated, so it returns 1 like the dead-male path below
  (same convention as `sub_080A20B8`). `GyorgFemaleEye` and `GyorgMaleEye` also
  get the missing-parent guard their siblings already had. From zelda-tmc-3ds
  #136/#140.

## v1.4.11 — hotfix: brazier crash from 1.4.10

### Fixed

- **Lighting a brazier could crash** (1.4.10 regression, issue #10). The
  cross-layer lantern fallback from 1.4.10 applied to any burnable tile, so the
  lantern could ignite a tile on the layer the player is not on and the
  spreading `FLAME` then carried a tile entry the room does not have:
  `Flame_Action1` read `((u16*)super->child)[3]` through NULL (far=0x6). The
  fallback now only crosses layers when the tile there is `TILE_TYPE_117` (an
  unlit torch), which is the Grimblade dojo case; every other burnable behaves
  as in 1.4.9. `Flame_Action1` also NULL-guards the child read.

## v1.4.10 — Grimblade dojo braziers can be lit

### Fixed

- **The Grimblade dojo braziers did not react to the Flame Lantern** (issue
  #10 follow-up). They are `TILE_TYPE_117` on `LAYER_TOP` while Link walks on
  `LAYER_BOTTOM`, and both halves of the lantern path look the tile up on the
  player's own layer: `itemLantern`'s gate
  (`sub_080B1BA4(..., collisionLayer, 0x40)`) never opened, so the burn
  animation never started, and `sub_0807AB44` would have found nothing to
  ignite either. Measured at the brazier tile (0x082): `gate(L1)=0`,
  `gate(L2)=0x40`, tile type on L2 = `0x75`. Both now retry on the other layer
  and the spawned `FLAME` carries that layer, so `SetTileType` changes the tile
  the `LightLevelSetManager` watches. The `sub_0807AB44` half mirrors
  zelda-tmc-3ds #139; the gate is ours.

## v1.4.9 — Palace of Winds boss room, Veil Falls Biggoron, dojo braziers

### Fixed

- **Palace of Winds boss room crashed on entry** (issue #11). The
  `GyorgBossObject` dispatcher runs `sub_080A1DCC` every frame, including the
  one where `SetupStart` has filled `heap->female/male1/male2` but not
  `mouth`/`tail` (`GyorgFemale_Setup` fills those on the female's first
  update), so `mouth->base.flags |= 0x80` wrote through NULL — the GBA write
  lands in the read-only BIOS mirror, the port faults. Guarded, with the tail
  child chain and the phase transitions that deref a male after it clears its
  own heap slot. `gyorgMale` also cleared that slot by raw word index
  (`((u32*)myHeap)[2]/[3]` aliased `male1`/`male2` on GBA but land inside
  `heap->female` with 8-byte pointers). From zelda-tmc-3ds #136/#140.
- **Veil Falls Top crashed on the way to the tornado / walking west past
  Biggoron** (issue #11, GBAtemp report). `bigGoron.c` addressed
  `gMapDataTopSpecial` as `&gUnk_02006F00[-0x4000]` and `gUnk_02006F00` as
  `gMapDataTopSpecial + 0x4000` — EWRAM adjacency that does not hold where the
  two are separate allocations: the first is unmapped, the second filled the
  wrong buffer and left Biggoron's BG1 slice blank. Both routed through the
  real buffers and the slice offset clamped, so a negative `xOffset` (huge as
  u32) can no longer leave the 16 KB buffer. From zelda-tmc-3ds #102.
- **Grimblade dojo braziers were invisible but kept their collision**
  (issue #10). `mode1.c` ordered the BGs with an exchange sort that could
  reorder equal-priority layers through unrelated swaps; the GBA tie-breaks by
  ascending BG index. Now an insertion sort, captured as
  `port/patches/viruappu-stable-bg-order.patch` and applied by both the PC and
  the Switch build. Verified against 11 scripted scenes: only the dojo and
  Biggoron frames change.

## v1.4.8 — Temple of Droplets waterfall lily pad

### Fixed

- **The room below the Temple of Droplets lily pad waterfall loaded no
  entities** (GBAtemp report). `Entities_TempleOfDroplets_LilypadWestB2_0`
  opens with `entity_raw type=0x5`, an unused kind the GBA spawns and deletes
  on its next update. The 1.4.3 terminator guard (`Port_RoomEntityKindValid`)
  rejected it and stopped the list at entry 0, so the B2 pad (type 1, local
  flag 0x73), the chest and the bollards never existed and Link landed in deep
  water after the pit. Kind 5 is now accepted; the port's update table deletes
  it exactly as the GBA does. Only list in the game with such an entry.

## v1.4.7 — Temple of Droplets boss door crash

### Fixed

- **Crash when opening the Temple of Droplets boss door** (GBAtemp report).
  `FrozenOctorok` legs (types 1-4) run `Action1` straight from their `Init`,
  before the mouth part (type 5) has stored itself in `heap->mouthObject`, so
  the first frame read `NULL->base.health`. The GBA reads BIOS garbage there
  and carries on; the port faulted as soon as the Element room loaded. The
  read is now NULL-guarded, as are the same-family reads in `octorokBoss.c`
  (camera target on `tailObjects[0]`, death explosion on `legObjects[0]`,
  mouth health at death, TAIL / TAIL_END deletes) — zelda-tmc-3ds #91/#97.
  Layout asserts added for `FrozenOctorokEntity` (`heap` at the shared
  `OctorokBossEntity` offset).

## v1.4.6 — Temple of Droplets sunbeam, statue reward, beetle crash

### Fixed

- **Temple of Droplets: the sunbeam never rendered** (GBAtemp report). Room
  managers receive their 16-byte `EntityData` by a fixed-offset copy that
  assumes no pointer members before the data; `TempleOfDropletsManager` has
  one, so its BG3 offsets read the X position and its `flag`/`localFlag`
  stayed 0 — no light column in any temple room, and the light-gated ice
  puzzles ran on a zero flag. The fields are now assigned explicitly
  (zelda-tmc-3ds #75).
- **Dark Hyrule Castle: destroying the four statues never set the reward
  flag** — same copy-offset defect in `AngryStatueManager` (#77).
- **Crash when a Beetle dies in the same frame as its mandibles**
  (`mandiblesProjectile` dereferenced a cleared link; from
  tmc-switch-community).

## v1.4.5 — The ending works

### Fixed

- **Credits never rolled after beating Vaati.** The outro script's "Roll
  Credits" call (`sub_0807FB94`, USA `0x0807FB95`) was missing from the port's
  script-function table, so the call was skipped and the outro just handed
  control back to the player. Found by diffing the table against
  zelda-tmc-3ds v2.0 (their fix dc3f5041, June 2026 — after our fork point).
- **Soft reset closed the app.** `SoftReset` was an `exit(0)` stub, so the end
  of the credits, "game over → no continue" and the Start+Select+A+B combo all
  quit to the home menu. It now restarts to the title the way the GBA BIOS
  does (longjmp back into `AgbMain`'s init; EWRAM/save data preserved).

### Notes from the zelda-tmc-3ds v2.0 review

Everything else in that release that touches the engine is either EU/JP
regional work (bomb/bottle/Goron/Cloud Tops save repairs, EU sprite maps) or
already in this tree (palette slot 15 alias, enemy death-FX NULL checks,
NPC gfx-load retry, GFX slot compaction guards, affine table alias across
subtasks). The Old 3DS PICA200 renderer and audio work do not apply.

## v1.4.4 — Drag-and-drop equipment on the second screen

### Added

- **ITEMS tab: six rings and drag-and-drop.** A and B as before, plus the four
  shortcut slots (X / Y / ZL / ZR) as a 2×2 block of smaller rings, each
  showing its item with a button badge. Drag an item from the grid onto any
  ring to assign it; drag a ring onto another ring to swap the two (A/B
  swaps go through the game's own equip path); drag a shortcut ring off every
  ring — or hold it — to empty that shortcut. Tap = A, hold = B and arming a
  ring still work; the D-pad reaches the new rings too. On panels too short
  for six rings the shortcut block hides and A/B stay as before.

### Changed

- Shortcut slots are labelled ZL / ZR (Switch names) instead of L2 / R2; the
  `config.json` keys `soft_l2` / `soft_r2` are unchanged.

## v1.4.3 — Hotfix: Lake Hylia (for real), cat swipe crash

### Fixed

- **Crash entering Lake Hylia** (GBAtemp, two reporters, all versions). 1.4.2
  guessed a stale asset tree; the real cause is in the code: the room init
  points the enemy respawn list at `Enemies_LakeHylia_Main`, which the port
  defined as a single zero `u32` instead of the 21-entry list at ROM
  `0x080F3D44`. The walk read `kind 0` and continued through `.bss`/heap,
  spawning garbage player items until `ItemInit` / `OpenSmallChest` faulted.
  It fires for every player who has not cleared the Temple of Droplets. The
  init now uses the ROM bytes, and the entity-list walks stop at the first
  entry whose kind is not a real entity kind (second line of defence behind
  the 1.4.2 terminator check).
- **Crash when a Hyrule Town cat swipes Minish Link.** The cat's hitbox table
  is packed 32-bit ROM pointers, read as 64-bit `Hitbox*` — two entries
  concatenated into one bad pointer (`0x0811111C0811111A`). Same class as the
  other packed-pointer tables already handled in the port; it was the last
  unguarded one.

## v1.4.2 — Hotfix: stale-asset room crash, in-app updater

### Fixed

- **Crash entering Lake Hylia from Lon Lon Ranch** (GBAtemp report, crash
  logs supplied). The room's entity list in the SD `assets/` tree — extracted
  by an early version and never refreshed — has no end marker, so the engine
  read past it and spawned garbage player items (`DataAbort` in `ItemInit`).
  Every room's entity / tile-entity list is now checked for its terminator
  when the area loads; a truncated one is replaced by the ROM structure and
  logged once in `assetfix.log`. This replaces the fixed whitelist of five
  known offsets and covers the 127 lists the current extractor also leaves
  unterminated.
- **In-app updater: "Current game NRO missing or invalid".** The installer
  looked for the game at a fixed name (`tmc_aleks_ultimate_nx.nro`) while
  releases ship as `tmc_aleks_ultimate_nx_v<ver>.nro`. It now replaces the
  NRO that was launched (hbmenu's `argv[0]`), with the backup next to it as
  `.bak`. Games installed under the documented name were never affected.

## v1.4.1 — Hotfix: townsperson crash, doors with 360° stick, Ezlo box, Pegasus steering

### Fixed

- **Crash talking to the girl with the cat (Hyrule Town, after the library
  quest)** — reported on GBAtemp, present since 1.3. Her dialogue calls a
  function by GBA ROM address (`sub_0806200C`); the port resolved every other
  townsperson dialogue but not this one and jumped to the raw address.
  `CALL_FUNC` dialogues now go through the port's function table, both in
  the townsperson NPC and in the script interpreter, and an unresolved one
  is logged instead of dereferenced.
- **Link getting stuck walking into doors with 360° stick movement.** Door
  and room-transition triggers are 6-pixel rectangles meant to be walked
  into straight; the stick landing 11° off an axis made Link slide along the
  frame. The two steps on either side of each axis now snap to it (22.5°
  cone); the other 24 directions are untouched.
- **Widescreen: TALK TO EZLO box overlapping the rupee / FPS counter.** HUD
  columns to the right of the text box stay anchored to the screen edge.

### Added

- **PEGASUS TURN WHILE DASHING** (SETTINGS → GAMEPLAY → QUALITY OF LIFE, on by
  default). The stock game only leans a dash 11° and stops it when you press
  the opposite direction; with this on, the dash turns toward the stick
  11° per frame (a corner is an 8-frame arc, a U-turn 16), Link's facing
  and the dash-sword hitbox follow, and only releasing the item or hitting a
  wall ends it. Off = original behaviour.

## v1.4.0 — Widescreen, tile renderer, quality of life

### Added

- **Widescreen 16:9 (284×160) in NORMAL mode**: wider camera, centred text
  box, HUD anchored to the edges; narrow rooms pillarboxed. BG3 overlays
  (cloud shadows, light rays, darkness, steam, rain) cover the whole view.
  SETTINGS → DISPLAY → SCREEN → WIDESCREEN, on by default.
- **Quality-of-life switchboard** (SETTINGS → GAMEPLAY → QUALITY OF LIFE):
  360° stick movement, spin attack by stick circle + B (1.5 s cooldown),
  one-button roll attack (CONTROLS → ROLL ATTACK, default RSTICK, refuses a
  button shared with TALK TO EZLO), shells cap 9999, no Ezlo hint after
  loading a save, figurine odds floor 20 %, Hero Mode, skip Ezlo tutorials.
  Persisted as `reborn_mask` / `roll_attack_button` in `config.json`.
- **Screen filters** (SETTINGS → DISPLAY → SCREEN FILTER):
  SCANLINES, SCANLINES SOFT, LCD GRID as a single GPU alpha overlay over the
  game rectangle — no CPU cost, all display modes. `screen_filter` in
  `config.json`.
- Settings pages with more than six rows are paged (MORE row); SYSTEM never
  pages; long values shrink instead of being cut.

### Changed

- **Software PPU renders per tile instead of per pixel** (backgrounds, sprites,
  compositing). Widescreen holds 60 FPS at 1020 MHz; DUAL/FLIP gain too.
  Verified pixel-identical against the previous renderer on 41 scripted
  captures.

### Fixed

- **Link over the door frame on house stairs / doorways / swamp sink**: the
  PPU implements GBA OBJ priority propagation (transparent higher-priority
  sprite lifts the sprite beneath — how `Object70` works), and the crash-
  context snapshot no longer calls `GetTileHazardType`, which rewrote Link's
  layer and priority every frame.
- Player items with an out-of-range id are dropped and logged instead of
  dispatching through garbage.
- Upstream 999sian/tmc post-0.9.3: `CheckRegionOnScreen` uses the effective
  view width; rolling room transitions run native and restore the wide camera;
  Minish Woods rays across the view; `sittingPerson` writes `condition` by
  name on 64-bit.

## v1.3.9 — Community fixes, upstream sweep, second-screen controls

### Fixed

- **Library bookshelf Minish could not be talked to** (GBAtemp report): the
  C-defined entity entry lacked the "scripted" flag bit, so the NPC never
  attached its script or registered as interactable.
- **Link half-hidden walking into house stairs / doorways and during the
  swamp sink**: the head-overlay sprite GBA draws is not rendered by the port;
  Link now keeps OBJ priority 2 (upstream / 3DS approach).
- **Second screen in Normal display mode vanished on Quest / Map / Items**: the
  overlay is now latched open by Minus independently of the tab.
- **Saves interchangeable with mGBA / VBA-M / cart dumps**: EEPROM blocks are
  now written in stream order; both orders auto-detected on load. A 1.3.8 or
  earlier NRO will not read a save written by 1.3.9.
- **Upstream 999sian/tmc v0.9.3 engine fixes ported** (verified by content):
  GBA-accurate entity update order and enemy-target reset; BIOS `ObjAffineSet`;
  full ice-velocity table; Great Fairy light (#87); Gregal softlock (#55);
  castle garden knights (#129); `gPaletteList[15]` alias; nine per-room entity
  lists filled from ROM (Mayor's house/cabin, Happy Hearth Inn 2F oracles);
  Vaati Reborn, ChuChu boss, Gyorg, tennis-ball and mushroom entity-pool
  guards; item-get retry; `{Player}` in figurine screens; Goron Kinstone
  callbacks; OOB guards (gfx groups, text banks, room properties, exit lists);
  GFX slot allocation/compaction guards; HDMA stopped between rooms;
  `GetEmptyEntity` NULL; NPC init retries on graphics exhaustion.

### Added

- Normal-mode second screen: 2-D D-pad navigation on Quest / Map / Items,
  A / B equip on Items, L / R cycle tabs, A on the map opens Link's region.

## v1.3.8 — Entity layout audit

### Fixed

- **Every entity type audited for 64-bit layout drift.** The last four
  hotfixes (Eyegore, WallMaster, Mazaal, Minish doors) were all the same
  defect: the Switch port widens pointers inside entities, so the game's
  generic code and each enemy/object's own state disagreed about where fields
  live. All ~130 entity structures were compared against the original GBA
  layout and corrected, with compile-time checks so it cannot regress.
  Affected: enemies whose wander/return position was overwritten by their own
  state (blade traps, flying pots, leevers, keatons, lakitus, darknuts,
  madderpillars, business scrubs, gibdos, Gleerok, Moldorm, Moldworm, Gyorg's
  children…), enemies with state inside the widened child pointer (mini
  slimes, mini fireball guys, wizzrobes, Vaati forms, Octorok boss), and
  objects whose room flags were read from the wrong bytes (warp points, heart
  containers, locked/metal/boss doors, eye switches, buttons, levers, statues,
  fans, bookshelves, pots, jail bars, pressure plates, spider webs…).
- **Moldorm and Gibdo no longer write past their own entity** into the next
  entity's link pointers.
- **Business scrubs** now see their room flag; **the picolyte bottle NPC** no
  longer has its state clobbered by the script engine; **Gyorg** reads its
  male half's state from the right place; per-enemy range parameters from
  room data are honoured again.

## v1.3.74 — Hyrule Town Minish doors hotfix

### Fixed

- **Minish-sized doors in Hyrule Town no longer vanish (#9).** Doors spawned
  by the Minish entrance manager checked its "spawned" bitfield through an
  Entity field that only overlapped it on GBA. On the 64-bit Switch port the
  manager structure is wider, so the check read pointer bits, failed, and
  every door deleted itself one frame after appearing. Doors now read the
  manager's real bitfield.
- **House signs, Goron merchant kinstone pieces, pushable-furniture
  puzzles and angry statues** used the same GBA-only overlap to report back to their manager
  and could not do so on Switch. They now write the manager's real field.

## v1.3.73 — Mazaal third-phase hotfix

### Fixed

- **Mazaal's vulnerable pillar now appears during the third inner phase.**
  Assigning the boss's child entity previously overwrote nearby phase state
  because a pointer is wider on the 64-bit Switch port than on GBA. The Mazaal
  head and pillar structures now preserve the original field layout, allowing
  the Fortress of Winds boss fight to be completed.

## v1.3.72 — Fortress of Winds and update notification

### Fixed

- **WallMasters and FloorMasters now detect and pursue Link correctly.** Their
  64-bit AI state layout now matches the original game, repairing the
  FloorMaster encounter in the Fortress of Winds Minish portal room.

### Added

- **Update popup.** When the game finds a newer release, it now shows an
  in-game notification with the target version and a short summary of the
  published changelog. Offline checks remain silent.

## v1.3.71 — Castor Wilds Eyegore hotfix

### Fixed

- **Eyegore statues in Castor Wilds kept their eyes closed and rejected bow
  shots.** A 64-bit structure-layout mismatch made the statues read entity
  metadata as their puzzle-completion flag, disabling their collision before
  the eye could open. Their fields now align with the original GBA layout, so
  arrows hit correctly and the bow puzzle can be completed.

## v1.3.7 — Cave of Flames collision hotfix

### Fixed

- **Link could walk on magma and pass through the movable stone barriers in
  the Cave of Flames boss-door room.** The native port had inverted one branch
  from the original GBA layer-transition routine. Crossing the affected cells
  incorrectly moved Link to the upper logical map layer while the room's lava
  and solid geometry remained on the lower layer.

- **The Gust Jar and Cane of Pacci appeared to stop working in the same area.**
  Their effects now stay on the same collision layer as Link and the room
  geometry, restoring item interactions after crossing those cells.

## v1.3.6 — Tingle and Lake Hylia hotfix

### Fixed

- **Talking to a Tingle sibling crashed in Hyrule Field.** The port's
  `GetFuserId` compatibility function carries two GBA return registers in one
  64-bit value: the fuser ID in the low word and the dialogue ID in the high
  word. Tingle used the full packed value as an index into the save, producing
  an address far outside `fuserProgress`. Scalar callers now explicitly take
  the low word; all affected NPC callers were migrated and guarded by a
  regression check.

- **The Lon Lon Ranch to Lake Hylia transition could freeze on white, then
  crash after reopening the game.** Both hardware reports faulted in
  `ExecuteScript` for Festari with a null context. On the 64-bit port the
  authoritative script pointer lives in a per-entity side table. Festari and
  Stockwell now read that table and skip script work when no context exists;
  `ExecuteScript` also rejects a null context at its boundary.

- **Recycled entity slots could retain a dead script context.** Entity deletion
  now clears the corresponding side-table entry before the slot is reused.

## v1.3.5 — the v1.3.3 save freeze

### Fixed

- **Creating a save file froze the game.** v1.3.3's atomic swap was performed
  per 8-byte EEPROM block: create tmc.sav.tmp, write 8 KB, close, remove
  tmc.sav, rename. Four SD metadata operations per block, ~160 blocks for a save
  and several hundred when the engine formats the EEPROM for a new game -- a
  measured 4096 filesystem operations where there should be 3. On hardware that
  is a freeze of minutes, and force-closing out of it left a stranded
  tmc.sav.tmp with no tmc.sav, because the remove had already run. Blocks now
  only mark the image dirty; Port_Save_Tick commits at most one swap per frame,
  driven from port_bios.c beside the autosave tick. The swap itself stays: a
  fragment on the card is how saves were lost to begin with. A complete stranded
  tmc.sav.tmp is adopted on load, so nobody bitten by v1.3.3 loses progress.

  Also added: tools/save_selftest, which compiles the real port_save.c on the
  host with fopen/remove/rename redirected to counting wrappers. It asserts the
  operation count, not just the behaviour -- the property that would have caught
  this before it shipped.

## v1.3.4 — screen-transition crash, and the updater brought back

### Fixed

- **Null owner crash on a screen transition.** DarkNutSwordSlash dereferenced
  `this->parent` in DarkNutSwordSlash_Init before the existing
  `parent == NULL -> DeleteThisEntity()` check a few lines below it, so a slash
  projectile ticked by ProjectileUpdate during GameMain_ChangeRoom -- respawned
  as a room entity with no owner yet -- faulted on `far = 0x12`, Entity.type's
  native offset. On GBA that read lands in the BIOS and the delete cleans up
  regardless. The check is hoisted above the dereference; DeleteThisEntity does
  not return, so the end state is retail's. Reported by digdat0 on the Lon Lon
  Ranch transition, resolved from the Atmosphere module base plus the archived
  .elf: ProjectileUpdate -> DarkNutSwordSlash.

- **A manifest with four changelog lines bricked the in-game updater.**
  JsonChangelog returned 0 on the entry past its cap of three, which fails
  TmcUpdate_ParseManifest outright, so the game reported "Update manifest
  rejected". v1.3.2 was the first release to ship four lines; the updater has
  been dead since. The published manifest was trimmed by hand to restore every
  install already out there -- a code fix cannot reach a copy whose updater is
  broken. Here the cap rises to 8 and an overflow is skipped instead of fatal.

- **The v1.3.3 crash-report anchor named the wrong process.** A crash is stored
  as crash_pending.bin and rendered by the next boot, so printing the anchor at
  write time described that later process, not the one holding the registers.
  digdat0's reports proved it: anchor 0xAB962EF0 minus its .elf address gave the
  base of the process that WROTE the log. It is now sampled at capture time and
  carried in the blob (context version 3).

### Diagnostics

- Crash reports name the script command being dispatched. A ScriptCommand_*
  handler that faults leaves no frame of its own -- digdat0's Tingle crash
  resolved to ExecuteScript and stopped, with 0x8a candidates and no way to
  narrow it. Recorded in the crash context rather than a breadcrumb, since
  scripts step every frame and would flush the ring.

### Still open

- Talking to a Tingle sibling in Hyrule Field crashes inside a script command
  handler. Not fixed; the next report will name the command.

## v1.3.3 — Lake Hylia crash, and achievements that really work offline

Hotfix for a reproducible crash entering Lake Hylia while heading to Syrup's
Hut for the Wake-Up Mushroom, plus the offline achievement cache missing the
one request that carries the set.

### Fixed

- **Out-of-range NPC sprite-table lookup.** `LoadExtraSpriteData(this,
  table[this->type])` indexed a 21-entry table of pointers with a `type` of
  64. The read ran 43 slots past the end into the font colour buffer BSS
  places behind it and produced a fake pointer, which the sprite loader then
  dereferenced — Data Abort. On GBA the same index reads a ROM word: wrong
  sprite, no crash. Both pointer tables of that shape (townspeople, children)
  are now bounded, and `LoadExtraSpriteData` treats a null table as "no extra
  parts" instead of faulting. A build check ties each bound to the table's own
  size. Why the NPC carries type 64 is still open; this only makes it
  survivable.

- **Offline achievements never cached the set.** `IsCacheable()` in
  port_ra_offline.c listed the endpoints an offline boot may replay from the SD
  card, and the game-data step was listed under its old name, `patch`. rcheevos
  12 fetches the set through `achievementsets` (rc_client_begin_load_game ->
  rc_api_init_fetch_game_sets_request_hosted) and never issues `patch` at all,
  so the cache stored login and startsession but not the payload the gallery is
  built from: an offline boot logged in from cache and then showed NO
  ACHIEVEMENT SET LOADED. Silent since v1.3.0. One online boot after updating
  writes the set; offline boots then work. A build check resolves the three
  init functions rc_client calls back to their endpoint strings and fails if any
  is not cacheable, so a library bump cannot re-introduce this.

- **Unlocked achievements kept their grey badge.** RetroAchievements serves two
  images per badge id (`155791.png` and `155791_lock.png`), but all three badge
  caches — the resident pixel cache, the gallery prefetch, and the unlock-toast
  download — keyed on the id alone and check the cache before the network. The
  first image to arrive won permanently, so an achievement whose badge had been
  prefetched while locked kept the grey locked art after unlocking: green title,
  grey picture. Cache entries are now keyed by state through one shared
  `Port_RA_Gallery_BadgeKey`, with the unlocked art deliberately not landing on
  the old path, which already holds locked art on installs that ran an earlier
  build. Old entries are never read again; deleting `switch/tmc/ra_badges/` is
  optional housekeeping.

- **A save could be lost by closing the game while it wrote.** The engine
  commits a save one 8-byte EEPROM block at a time, ~160 times per file, and
  port_save.c flushed after every block with `fopen("tmc.sav", "wb")` -- which
  truncates the file to zero before rewriting all 8 KB. Killing the process
  inside any of those windows (closing homebrew from the HOME menu does it) left
  tmc.sav short; the loader ignored fread's return value, the engine saw a
  broken header and formatted, and all three save files were gone. The flush now
  writes a temp image and swaps it in, so the live file is only ever replaced by
  a complete one; the loader refuses anything that is not a whole EEPROM image
  and falls back to a session-start `tmc.sav.bak`. Reported and reproduced
  2026-09-08.

- **Achievements earned offline never reached the server.** The unlock was
  written to `ra_unlock_queue.bin` correctly, but the only caller of the drain
  was RC_CLIENT_EVENT_RECONNECTED -- an event rc_client raises only after a
  disconnect *in the same session*. An unlock earned offline in a run that then
  exited was never looked at again, which is precisely the case the on-disk
  queue exists for. The queue is now drained whenever a game finishes loading,
  the "every boot" contract its own header always stated.

### Diagnostics

- Crash reports now print an `anchor` line: the runtime address of a known
  function, so the load base is `anchor - (its address in the .elf)` and `pc`
  resolves to a function name from the report alone. Previously that base lived
  only in Atmosphere's own crash report -- the file that never arrives with the
  bug report. A Kinstone fusion also drops a `FUSE_BEGIN` breadcrumb naming the
  fuser and the candidate slot.

## v1.3.1 — Cave of Flames lava platforms, properly this time

Hotfix for two reports against v1.3.0: platforms still missing on B2, and in
one room the Gust Jar and Cane of Pacci stopping too.

### Fixed

- **Four more under-indexed data symbols.** v1.3.0 fixed one truncated
  structure and assumed the pattern was "symbol opens with a pointer word".
  The real rule is that a symbol's extent runs to the next symbol, and the
  index only ever records its first `.incbin` fragment. Under that rule there
  are five affected symbols, not two — including Cave of Flames B2's platform
  group (176 bytes recorded as 32, ten platforms recorded as two) and two
  outside the dungeon entirely, in Hyrule Town and near Lon Lon Ranch. The
  build now re-derives the table from the decompilation and fails if a sixth
  appears.

- **Items no longer die alongside the platforms.** Entities share one 72-slot
  pool, so a spawner running off the end of a truncated buffer consumed the
  pool and left the Gust Jar and Cane of Pacci with nowhere to spawn their
  effects. v1.3.0's runaway cap was 64 — nearly the whole pool, so it stopped
  the bad reads without saving the items. It is now derived from the pool size
  (9 of 72).

## v1.3.0 — Português (Brasil), Cave of Flames, offline achievements

### Added

- **The whole game in Brazilian Portuguese.** 2910 messages across 80 banks —
  dialogue, signs, item text — not just the menus. Brazilian, not European:
  *salvar* not *guardar*, *você* not *tu*, *tela* not *ecrã*. Runs on the USA
  ROM; language and ROM region are independent. Accented glyphs are composed
  from the existing font at runtime so they match the rest of the text.

- **Offline RetroAchievements.** The session is cached so the achievement set
  loads with no network, and unlocks earned offline are written to the SD card
  and sent on reconnect with their original unlock time. Softcore only, the
  condition RetroAchievements attaches to this pattern. This is the least
  tested code in the release: offline earning and sync were not verified on
  hardware before publishing.

### Fixed

- **Cave of Flames B1: the lava platform never appeared**, leaving a crossing
  that could not be made. The asset index is generated from `.incbin`
  directives, so a data symbol beginning with a pointer word is recorded four
  bytes past its true start — that room's platform data was sized as 4 bytes
  instead of 32, and the spawner walked off the end of the buffer. Both
  affected symbols now carry their true extent, and the game falls back to the
  ROM whenever a room property is shorter than the structure it holds, so the
  fix reaches existing installs without regenerating assets. Logged to
  `assetfix.log`.

- **The second screen no longer spoils the overworld.** Undiscovered regions
  are covered and cannot be tapped into, matching the in-game map.

- Minish Path leaves and parallax at the top of vertical rooms.
- Sword charge graphics facing east; arrow collision in all four directions.
- Gleerok's fire and neck segment bounds.
- Pullable mushroom child lifetime.
- Delayed entity loader spawn-bit ordering.
- A late-game Vaati progression flag that could leave a save unable to advance.
- Graphics table bounds hardened against out-of-range indices.

## v1.0.2 — diagnostics in release builds

Makes released builds self-diagnosing, so a bug report can carry evidence
instead of a description. No gameplay changes.

### Added

- **Boot log in release builds.** Released builds now write
  `/switch/tmc/tmc.log` (build identity, asset bootstrap, ROM symbol
  resolution, network bring-up, and any failure along the way) and
  `/switch/tmc/startup.log` (per-phase boot timings). Previously both were
  compiled out of release builds, so a player's build could produce no
  evidence at all.

  This is close to free: every per-frame gameplay trace is still discarded
  before the game loop starts, exactly as before, so nothing is written to the
  SD card during play. `tmc.log` self-trims at 2 MiB.

- **Documented crash reporting.** Crash reports were already produced by
  release builds — that was never a released feature people knew about. If the
  game crashes it writes `/switch/tmc/crashlogs/`, alongside the system's own
  report in `/atmosphere/crash_reports/`.

- **[Reporting a bug](README.md#reporting-a-bug)** section in the README, with
  the exact file paths to attach.

### Notes

- If you are on v1.0.1 nothing is broken; this release only makes future
  problems easier to diagnose. Updating is still recommended, because any bug
  you hit afterwards will come with logs attached.

## v1.0.1 — Mt. Crenel hotfix

Fixes a single rendering bug reported within hours of v1.0.0. Everything from
v1.0.0 is preserved; no save or configuration migration is required.

**This is also the first update deliverable through the in-app updater** — if
you are on v1.0.0, the game will offer it to you under CONFIG → SYSTEM.

### Fixed

- **Black background at the top of Mt. Crenel.** At the mountaintop the
  weather-change manager cross-fades the background palettes from a 26-palette
  block (`gPalette_549`). The port allocated that block but the code that was
  supposed to fill it from the ROM's palette data was never written, so it
  stayed all zeros — and a palette of zeros is pure black. The cross-fade
  blended the background to black while Link, enemies and the HUD (sprite
  palettes, untouched by the fade) rendered normally. The block is now
  populated from the ROM at load, verified against the USA ROM's actual
  palette data.

## v1.0.0 — the first stable release

The first release this project considers stable. It adds an in-app updater, a
live position marker on the second-screen map, and a rebuilt autosave store,
and it corrects the project's attribution of its own lineage.

Everything from v0.1.2 is preserved. No save or configuration migration is
required: existing `tmc.sav`, autosave data and `config.json` are used as-is.

### Added

- **In-app updater.** The game can now check for, download and install its own
  updates from the second screen, under SYSTEM. It is deliberately conservative:

  - Update metadata comes from a project-controlled manifest with a **closed
    schema** — any unknown key, duplicate key, wrong channel, non-HTTPS URL or
    malformed field causes the whole manifest to be rejected. It is not a
    GitHub release scrape.
  - The expected **size and SHA-256 are pinned before a single byte** of the
    new build is fetched, and the download is verified against them.
  - Downloads are HTTPS-only, with HTTPS-only redirects and certificate
    verification.
  - Installing **creates and verifies a backup** of the current build
    (`tmc_aleks_ultimate_nx.bak`) before the installed game is touched. If any
    step fails, the backup is restored automatically and the installed game is
    left exactly as it was.
  - Progress is journalled, so an interrupted install is recoverable rather
    than leaving a half-written game.

  After installing, close the game and open it again to run the new version.

- **Link's position marker on the second-screen MAP tab.** The map now shows
  where you actually are, live.

### Changed

- **Rebuilt autosave storage.** Autosave now uses a checksummed three-slot ring
  with an explicit discovery rule, never renames a file into place, and
  migrates older autosave data forward on first run. The goal is that a crash
  or a power loss mid-write can never leave you without a readable autosave.
- **Corrected lineage and attribution.** Earlier releases credited
  [EstebanPdN/zelda-tmc-3ds](https://github.com/EstebanPdN/zelda-tmc-3ds) only
  as a *reference*. That was wrong. This edition's core actually **descends
  from that project** — the Switch tree was branched from its native port at
  commit `afdde1b7` (2026-05-10), where 742 of 768 core source blobs match.
  It is now credited as a direct code ancestor. See
  [CREDITS.md](CREDITS.md#on-the-estebanpdn-fork-point).

### Fixed

- **Pause map regressions.** A stale HDMA state is now reset when the pause map
  is opened, map layer offsets use the native layout, and missing map assets
  are repaired on the fly instead of rendering wrong.
- **Autosave recovery.** Autosave data written by older versions is quarantined
  rather than misread, and recovery no longer depends on write ordering that
  the SD card does not guarantee.
- Menu fixes in the figurine viewer and the pause menu.
- Further native-port gameplay fidelity work, including collision handling.

### Known limitations

- True widescreen is not part of this release.
- The updater replaces the game NRO only. Your ROM, saves, assets and settings
  are never touched by it.

## v0.1.2 — sword hitbox hotfix

A minimal collision hotfix. No other gameplay, content or configuration
changes: everything from v0.1.1 is preserved.

### Fixed

- **Sword collision could be mirrored to the wrong side during certain
  right-facing attacks.** The horizontal mirror applied to the sword's
  damage hitbox was not taking effect, so those attacks tested collision on
  the opposite side of Link from the one being attacked.
- Improved native-port gameplay fidelity.

### Notes

- No save or configuration migration is required.

## v0.1.1 — clean-install hotfix

A first-run and stability hotfix. No gameplay content changes: everything
from v0.1.0 is preserved.

### Fixed

- **Clean-install first boot on real Nintendo Switch hardware.** A fresh
  `/switch/tmc/` containing only the NRO and your own ROM now generates its
  runtime assets and reaches the title screen.
- **Build-state path handling on `sdmc:/`.** The Switch device prefix broke
  path canonicalisation, so a successful extraction was recorded as a
  failure.
- **Repeated asset extraction.** The cache state marker was never written,
  so every launch re-extracted from scratch.
- **Extraction stability and filesystem durability**, including bounds and
  overflow hardening in the asset reader and LZ77 self-reference handling.
- Standard error is routed to an internal sink on Switch; no `/dev/null` is
  used, which previously could be fatal.
- The applet message queue is pumped during extraction, so the system no
  longer sees the app as unresponsive while it works.

### Changed

- **First-run extraction is faster**: development-only editable output is no
  longer written. Expect around a minute or more on the first launch,
  depending on SD-card speed; later launches reuse the cache.
- The contextual Ezlo/hat shortcut now defaults to **Left Stick click
  (LSTICK)** instead of **L**, so L keeps its normal GBA and menu duties.
  `CONTEXT L` is still selectable in CONFIG. An existing configuration still
  on the old default is migrated automatically; a binding you chose yourself
  is left alone.

### Not in this release

- Automatic CPU clock management. It is still being evaluated and no clock
  is touched, exactly as in v0.1.0.
- The update checker, deferred to v0.2.0. Nothing is downloaded or installed
  by this release.

## v0.1.0 — first public release

The first public build of Alek's Ultimate NX Edition. Everything below is
relative to the upstream base this Switch tree was forked from (see
[CREDITS.md](CREDITS.md)).

### Nintendo Switch port

- Native Switch target (libnx + SDL), packaged as homebrew NRO with custom
  icon.
- Threaded software PPU rendering (per-scanline worker pool) for real-hardware
  performance.
- Application-mode oriented; docked and handheld both supported.

### Display layouts

- Three runtime-switchable display modes: **NORMAL**, **DUAL** (game +
  second-screen panel) and **FLIP 270** (vertical composition for physically
  rotated play).
- Configurable geometry: DUAL game scale 2X/3X, DUAL panel size 70–90%, FLIP
  panel size 70–100%, and adjustable screen gaps; NORMAL integer screen
  scaling.
- Quick display-mode switch chord (PLUS + ZR).

### Second screen

- Four-tab companion panel rendered from the game's own ROM-decoded art:
  **QUEST** (Story Guide: quest, objective, hint, location), **MAP**
  (overworld and dungeon maps, live player marker, follow cam, windcrest
  pins, floor auto-return), **ITEMS** (A/B rings plus X/Y/ZL/ZR shortcut
  slots), **CONFIG** (all settings).
- Touchscreen interaction across tabs, settings and item assignment.
- Panel backdrop styles (parchment pattern / cream / dark).
- Contextual R-button **Action Hint** with OFF / CONTEXTUAL / ON setting.

### Controls

- Full rebinding of the six GBA controls plus a Controls Reference screen.
- Dedicated **Talk to Ezlo** shortcut (contextual L by default, rebindable).
- Four extra item shortcut slots (X/Y/ZL/ZR) with persistent assignments.

### RetroAchievements

- Login/logout, game recognition, Rich Presence, real unlock notifications
  with real badge artwork (cached), six toast styles, and a local test
  notification.

### Localization

- Port-owned UI localized into English, Español, Français, Deutsch, Italiano —
  including the Story Guide. Correct accented rendering throughout the panel
  UI. (Nintendo's original in-game dialogue localization is untouched.)

### Saves / system

- Port-managed **Autosave** with **Load Autosave** (separate `autosave.bin`;
  never overwrites the game's own save).
- **Return to Title** with confirmation.
- Read-only **Version** row (v0.1.0).

### Performance / startup

- Substantially reduced startup time by removing a legacy per-page ROM
  extraction step from boot (roughly 13–14 s to title observed on tested
  hardware).
- Second-screen repaint caching so the panel only repaints when its content
  changes.

### Rendering fixes

- Fixed the **X and Y item shortcuts being swapped**: the default bindings had
  the X slot firing on the physical Y button and vice versa. Physical X now
  drives the X shortcut and physical Y the Y shortcut. A config written by an
  earlier build is corrected automatically on first launch, unless its
  shortcut bindings were hand-edited (those are left alone).
- Fixed the Deepwood Shrine rotating-barrel room rendering flat/untextured:
  the affine background's per-scanline HBlank-DMA register updates are now
  applied and the BG2 reference point is modelled as the hardware latch it is,
  fixing both the missing texture and its vertical phase during rotation.
  Verified on real hardware.

### UI polish

- Heart display laid out for the full 20-heart maximum at a constant heart
  size (wraps rows instead of shrinking).
- Larger, more readable rupee counter, consistent across tabs.
