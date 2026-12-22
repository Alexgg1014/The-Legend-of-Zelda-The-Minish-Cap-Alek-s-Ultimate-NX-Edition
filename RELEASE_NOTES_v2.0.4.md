# Alek's Ultimate NX Edition v2.0.4

Fixes the randomizer's missing Bomb Bags and Wallets, and makes save files use
the same layout as the original cartridge.

The in-app updater installs it as usual (copy `tmc_aleks_ultimate_nx.nro` to
`/switch/tmc/` as is if installing by hand).

## Please read: saves are converted

- Your existing saves and autosaves are converted automatically when they are
  loaded. The original file is kept as `tmc.sav.pre-2.0.4`, next to `tmc.sav`.
- **Do not go back to an older version after saving with 2.0.4**: it would
  misread the converted save. To go back, first rename `tmc.sav.pre-2.0.4` to
  `tmc.sav`.

## Fixed

- **Randomizer: Bomb Bags and Wallets are now in the seed** (issue #25). The
  logic believed you started with a Bomb Bag, three Wallets and a Bottle, so
  they were never placed. New seeds include them.
- **Existing randomizer files keep their seed** and receive the items they were
  missing the next time you load them.
- **Randomizer: the dog food is the real item now.** It used to be handed out
  as an empty Bottle, which left the dog's check locked.
- **Randomizer: Stockwell's shop** keeps its shuffled items on the shelf until
  you collect them, whatever you already carry.
- **Saves use the cartridge layout** (issue #19). Story flags and dungeon data
  were stored one byte off, so saves could not be exchanged with emulators.

## Notes

The conversion was checked on PC with many real saves, but this build has not
had a long run on console yet. The randomizer is still a Beta. If something
looks wrong after updating, keep `tmc.sav.pre-2.0.4` and open an issue.

## Includes

Everything from 2.0.3 (Leever crash) and earlier — see the changelog.
