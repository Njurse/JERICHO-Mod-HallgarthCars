# JERICHO-Mod-HallgarthCars
The showcase for BAKE - Hallgarth's Pontiac Firebird, lovingly crafted and imported for use in Driver 2 under the JERICHO carhacks ecosystem.

## Install
From the in-game mod store (Hallgarth's Cars): install, then **Mods -> enable** Hallgarth's Cars, then play.
`default-enabled` is false, so packbanks (carhacks) registers HALLGRTH only after that enable
writes `hallgarthcars = 1` in `modlist.ini`. The Firebird shows up in the car menu under HALLGRTH.

## What's new in 0.1.6
- The Firebird is the HALLGRTH bank (`banks/hallgarth/`): updated model with its own paint pages, scale and wheels fixed, clean/damaged/low LODs, sounds and a car-select picture.
- It replaces the old HALLCHCG bank, so the car no longer shows up twice. The old bank is still in this repository's history.
- `bank.json` no longer names a donor LEV that was never in the bank (`declare.donor.lev` and `donor_dir` were dead keys; the bake ignores them). `declare.donor.city` stays as a label. A rebake gives a byte-identical LEV, LCF and RAW.
- Known bake note: the damaged wheel sprite's backdrop is index 15 on page 67, so its corners can draw until that page is re-baked with `carbank_page.py --transparent c0e8f8`.

## Rebuild
Needs the BAKE tools: `python bake/tools/car/carbank_bake.py banks/hallgarth/bank.json -o build`. The car's editable OBJ/MTL sources live with the author and are not shipped.
