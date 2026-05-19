# Reference — TA: Kingdoms Weapons

Every `[WEAPONn]` sub-section harvested from every `units/*.fbi`.
TA:K embeds weapon stats directly inside each unit's FBI rather than
maintaining a separate `weapons/` directory like TA does, so each row
here is tied to exactly one owner unit.

**198 weapon definitions** across **141
weapon-bearing units**.

Each weapon's `Owner` is the `unitname=` of the FBI it lives in.
`Slot` is the `[WEAPONn]` section name within that FBI (units carry up
to three slots). `Type` is the inline `type=` field, typically
`Ballistic`, `Missile`, `Magical`, or `Melee`. `Range` is in pixels;
`Damage` is the `[DAMAGE].default` value (per-target overrides exist
but are not shown).

Column definitions are documented in the kbot format docs:

- **TDF format** (the on-disk syntax these fields live in) — see
  [FBI / TDF / OTA](https://github.com/coreprime/kbot/blob/main/docs/formats/tdf.md)
  in the kbot documentation.
- **Weapon archetype taxonomy** — see
  [Gamedata: weapons.tdf reference](https://github.com/coreprime/kbot/blob/main/docs/formats/gamedata.md#weaponstdf--weapon-tdf-reference).
- **How weapons hook into units** — the inline `[WEAPONn]` model is
  TA:K-specific; TA uses a separate `weapons/*.tdf` directory instead
  (see the
  [TA vs TA:K matrix](https://github.com/coreprime/kbot/blob/main/docs/formats/compare.md)).

Cross-reference unit codes with [TA:K unit IDs](tak-units.md).

> [!TIP]
> **To regenerate this page**, run `kbot document --game takingdoms`
> (or `task document-tak`).

## Contents

- [Aramon weapons](#aramon-weapons)
- [Taros weapons](#taros-weapons)
- [Veruna weapons](#veruna-weapons)
- [Zhon weapons](#zhon-weapons)
- [Creon weapons](#creon-weapons)
- [Monsters weapons](#monsters-weapons)
- [Wildlife weapons](#wildlife-weapons)
- [NPCs weapons](#npcs-weapons)
- [Used-by cross-reference](#used-by-cross-reference)

---

## Aramon weapons

35 weapon definitions.

| Owner | Slot | Display name | Type | Range | Damage |
|-------|------|--------------|------|------:|-------:|
| `ARAGREN` | `WEAPON1` | Explosive | ballistic | 503 | 1003 |
| `ARAKNIGH` | `WEAPON1` | Flail | melee | 100 | 333 |
| `ARASPY` | `WEAPON1` | Deadly Dagger | ballistic | 175 | 710 |
| `ARABOW` | `WEAPON1` | Standard Arrow | ballistic | 550 | 476 |
| `ARASMITH` | `WEAPON1` | Hammer | melee | 55 | 500 |
| `ARAWAR` | `WEAPON1` | cannon | ballistic | 485 | 1088 |
| `ARABROAD` | `WEAPON1` | Sword | melee | 55 | 640 |
| `ARABUILD` | `WEAPON1` | Hammer of the Masonic Temple | ballistic | 200 | 216 |
| `ARACAN` | `WEAPON1` | Cannon | ballistic | 600 | 2000 |
| `ARADRAG` | `WEAPON1` | Fire Breath | line of sight | 600 | 845 |
| `ARASIEGE` | `WEAPON1` | Mounted Ballista | ballistic | 525 | 1105 |
| `ARATRE` | `WEAPON1` | Cannon | ballistic | 2700 | 2001 |
| `ARAGOD` | `WEAPON1` | Magical Sword | melee | 40 | 6300 |
| `ARAPULT` | `WEAPON1` | Cannonball | ballistic | 750 | 1250 |
| `ARAAT` | `WEAPON1` | Arrow | ballistic | 500 | 225 |
| `ARASSH` | `WEAPON1` | ARASSH Cannonballs | line of sight | 600 | 1125 |
| `ARAPRIES` | `WEAPON1` | Earthquake | remote effect | 250 | 750 |
| `ARAKING` | `WEAPON1` | Lightning | line of sight | 250 | 950 |
| `ARASWORD` | `WEAPON1` | Sword | melee | 30 | 360 |
| `ARATRANS` | `WEAPON1` | Anti-Air Arrows | ballistic | 350 | 826 |
| `ARAARCH` | `WEAPON1` | Bow and Arrows | ballistic | 450 | 213 |
| `ARAPAL` | `WEAPON1` | Sword | melee | 100 | 750 |
| `ARAGREN` | `WEAPON2` | Incendiary | ballistic | 512 | 684 |
| `ARAPRIES` | `WEAPON2` | Hail Shower | remote effect | 400 | 70 |
| `ARAKING` | `WEAPON2` | Meteor | line of sight | 400 | 2000 |
| `ARAGOD` | `WEAPON2` | Earthquake | remote effect | 500 | 3077 |
| `ARADRAG` | `WEAPON2` | Fire Ball | guided | 700 | 845 |
| `ARASIEGE` | `WEAPON2` | Anti-Air Arrows | line of sight | 510 | 550 |
| `ARABOW` | `WEAPON2` | Tracking Arrow | guided | 550 | 576 |
| `ARAAT` | `WEAPON2` | Arrow | ballistic | 500 | 225 |
| `ARAGREN` | `WEAPON3` | Stun | ballistic | 487 | 538 |
| `ARAPRIES` | `WEAPON3` | Turn To Stone | line of sight | 300 | 1 |
| `ARAKING` | `WEAPON3` | Earthen Wave | remote effect | 120 | 5000 |
| `ARADRAG` | `WEAPON3` | Earthquake | remote effect | 450 | 1500 |
| `ARABOW` | `WEAPON3` | Paralyze Arrow | ballistic | 550 | 500 |

## Taros weapons

45 weapon definitions.

| Owner | Slot | Display name | Type | Range | Damage |
|-------|------|--------------|------|------:|-------:|
| `TARTROOP` | `WEAPON1` | Mean Swordy | melee | 85 | 420 |
| `TARPRIES` | `WEAPON1` | Lightning | line of sight | 275 | 750 |
| `TARWITCH` | `WEAPON1` | Tornado | wandering | 150 | 50 |
| `TARARCH` | `WEAPON1` | Flame Arrow | ballistic | 450 | 355 |
| `TARBEAK` | `WEAPON1` | Egg Bomb | ballistic | 200 | 807 |
| `TARBLACK` | `WEAPON1` | Bow and Arrows | ballistic | 300 | 189 |
| `TARCAGE` | `WEAPON1` | fireball | ballistic | 490 | 245 |
| `TARCAN` | `WEAPON1` | Fireball | ballistic | 550 | 817 |
| `TARCSHIP` | `WEAPON1` | Fire Ball | guided | 820 | 2500 |
| `TARDEMON` | `WEAPON1` | Sword | melee | 100 | 570 |
| `TARDRAG` | `WEAPON1` | Fire Breath | line of sight | 625 | 796 |
| `TARGOD` | `WEAPON1` | Claws of Belial | melee | 40 | 5500 |
| `TARZOM` | `WEAPON1` | Knuckle Samwich | melee | 50 | 350 |
| `TARNECRO` | `WEAPON1` | Fire Ball | line of sight | 420 | 790 |
| `TARANG` | `WEAPON1` | Death Sword | guided | 140 | 9000 |
| `TARSPOUT` | `WEAPON1` | Real fire | line of sight | 255 | 610 |
| `TARHAND` | `WEAPON1` | Swinging Melee | melee | 300 | 711 |
| `TARHEL` | `WEAPON1` | Fire Ball | line of sight | 400 | 400 |
| `TARSHIP` | `WEAPON1` | Ghost Cannon | ballistic | 485 | 311 |
| `TARSH` | `WEAPON1` | lightning | line of sight | 500 | 1350 |
| `TARKAM` | `WEAPON1` | Bite | melee | 500 | 10 |
| `TARKNIGH` | `WEAPON1` | fire_breath | line of sight | 600 | 790 |
| `TARLICH` | `WEAPON1` | Death Aura | remote effect | 60 | 800 |
| `TARMAGE` | `WEAPON1` | Death Breath | line of sight | 200 | 469 |
| `TARFIRE` | `WEAPON1` | Fire Ball of Gloom | guided | 900 | 600 |
| `TARPRIE2` | `WEAPON1` | Lightning | line of sight | 275 | 750 |
| `TARMIND` | `WEAPON1` | Individual Mind Control | line of sight | 300 | 1 |
| `TARDRAG` | `WEAPON2` | Fire Ball | guided | 675 | 796 |
| `TARHEL` | `WEAPON2` | Guided Fire Ball | guided | 360 | 650 |
| `TARNECRO` | `WEAPON2` | Guided Fire Ball | guided | 400 | 1020 |
| `TARANG` | `WEAPON2` | Fire Bomb | guided | 1500 | 6000 |
| `TARWITCH` | `WEAPON2` | Thunderbolt | line of sight | 225 | 492 |
| `TARPRIE2` | `WEAPON2` | Ball Lightning | guided | 600 | 925 |
| `TARGOD` | `WEAPON2` | Fire Vortex | wandering | 200 | 2321 |
| `TARMAGE` | `WEAPON2` | Fire Swirl | guided | 1200 | 800 |
| `TARPRIES` | `WEAPON2` | Ball Lightning | guided | 600 | 925 |
| `TARMIND` | `WEAPON2` | Area Mind Control | remote effect | 199 | 1 |
| `TARPRIES` | `WEAPON3` | Fire Bomb | guided | 600 | 825 |
| `TARHEL` | `WEAPON3` | Fire Wave | remote effect | 120 | 2600 |
| `TARPRIE2` | `WEAPON3` | Fire Bomb | guided | 600 | 825 |
| `TARDRAG` | `WEAPON3` | Ring of Fire | remote effect | 450 | 2025 |
| `TARANG` | `WEAPON3` | Wrath | remote effect | 100 | 1080 |
| `TARMAGE` | `WEAPON3` | Fire Storm | remote effect | 447 | 300 |
| `TARWITCH` | `WEAPON3` | Ice Storm | remote effect | 300 | 555 |
| `TARNECRO` | `WEAPON3` | Fire Wave | remote effect | 120 | 5000 |

## Veruna weapons

33 weapon definitions.

| Owner | Slot | Display name | Type | Range | Damage |
|-------|------|--------------|------|------:|-------:|
| `VERHARP` | `WEAPON1` | harpoon | line of sight | 710 | 1089 |
| `VERKNIGH` | `WEAPON1` | Spear | ballistic | 320 | 301 |
| `VERTRE` | `WEAPON1` | trebuchet | ballistic | 2537 | 1845 |
| `VERBAL` | `WEAPON1` | Bolt | ballistic | 860 | 1338 |
| `VERBALL` | `WEAPON1` | dropped cannonball of love | ballistic | 200 | 1270 |
| `VERTRANS` | `WEAPON1` | Arrow | ballistic | 580 | 282 |
| `VERBERS` | `WEAPON1` | Axe/Sword | melee | 40 | 760 |
| `VERCEN` | `WEAPON1` | Bow and Arrows | line of sight | 605 | 278 |
| `VERCRUS` | `WEAPON1` | Sword | melee | 80 | 615 |
| `VERDRAG` | `WEAPON1` | Fire Breath | line of sight | 525 | 795 |
| `VERTOWER` | `WEAPON1` | Cannon | line of sight | 580 | 1150 |
| `VERSWORD` | `WEAPON1` | Sword | melee | 30 | 380 |
| `VERFLAG` | `WEAPON1` | Bow and Arrows | ballistic | 450 | 413 |
| `VERFLTWR` | `WEAPON1` | harpoon | ballistic | 710 | 1089 |
| `VERGOD` | `WEAPON1` | Trident of the Angel | melee | 40 | 5600 |
| `VERSCOUT` | `WEAPON1` | arrow | ballistic | 580 | 214 |
| `VERAT` | `WEAPON1` | Arrow | ballistic | 480 | 200 |
| `VERLIGHT` | `WEAPON1` | Flame Beam | ballistic | 480 | 125 |
| `VERARCH` | `WEAPON1` | Bolt | line of sight | 431 | 293 |
| `VERLIHR` | `WEAPON1` | Water Ball | ballistic | 355 | 799 |
| `VERMAGE` | `WEAPON1` | Water Ball | line of sight | 400 | 1500 |
| `VERPULT` | `WEAPON1` | Rocky in the Sky | ballistic | 800 | 1513 |
| `VERMUSK` | `WEAPON1` | Musket | ballistic | 550 | 693 |
| `VERMAN` | `WEAPON1` | cannon | ballistic | 800 | 1332 |
| `VERMER` | `WEAPON1` | Trident | melee | 300 | 810 |
| `VERMORT` | `WEAPON1` | Mortar | ballistic | 1450 | 1587 |
| `VERMAGE` | `WEAPON2` | Water Burst | guided | 600 | 2001 |
| `VERGOD` | `WEAPON2` | Water Vortex | wandering | 150 | 2200 |
| `VERDRAG` | `WEAPON2` | Water Ball | guided | 800 | 795 |
| `VERBALL` | `WEAPON2` | anti-air arrows | ballistic | 450 | 161 |
| `VERAT` | `WEAPON2` | Arrow | ballistic | 480 | 200 |
| `VERMAGE` | `WEAPON3` | Water Blast | remote effect | 120 | 5000 |
| `VERDRAG` | `WEAPON3` | Tsunami | remote effect | 450 | 3150 |

## Zhon weapons

31 weapon definitions.

| Owner | Slot | Display name | Type | Range | Damage |
|-------|------|--------------|------|------:|-------:|
| `ZONHARP` | `WEAPON1` | Individual Mind Control | line of sight | 300 | 1 |
| `ZONLORD` | `WEAPON1` | bolo | ballistic | 500 | 200 |
| `ZONBASIL` | `WEAPON1` | Individual Turn To Stone | line of sight | 300 | 1 |
| `ZONDRAG` | `WEAPON1` | Fire Breath | line of sight | 600 | 851 |
| `ZONWOLF2` | `WEAPON1` | Bite | melee | 300 | 402 |
| `ZONWOLF` | `WEAPON1` | Blade | melee | 300 | 818 |
| `ZONDRAKE` | `WEAPON1` | Fire Breath | line of sight | 500 | 721 |
| `ZONFLIES` | `WEAPON1` | lightning | line of sight | 500 | 520 |
| `ZONGIANT` | `WEAPON1` | Flying Stones | ballistic | 900 | 1269 |
| `ZONGLYPH` | `WEAPON1` | lightning | line of sight | 607 | 492 |
| `ZONGOB` | `WEAPON1` | Dead Guy Bone | melee | 50 | 181 |
| `ZONGOD` | `WEAPON1` | Hurricane | wandering | 200 | 2400 |
| `ZONGRYP` | `WEAPON1` | Throwing spear | ballistic | 510 | 340 |
| `ZONHAND` | `WEAPON1` | Whip | melee | 100 | 180 |
| `ZONBAR` | `WEAPON1` | Teeth | melee | 985 | 1584 |
| `ZONTROLL` | `WEAPON1` | Axe Thingy | melee | 34 | 450 |
| `ZONHURT` | `WEAPON1` | Lightning | line of sight | 500 | 1031 |
| `ZONTER` | `WEAPON1` | spear | ballistic | 422 | 270 |
| `ZONHUNT` | `WEAPON1` | Lightning | line of sight | 500 | 1031 |
| `ZONSWAMP` | `WEAPON1` | Claws | melee | 300 | 579 |
| `ZONSPIDE` | `WEAPON1` | Claws | line of sight | 200 | 200 |
| `ZONKRAK` | `WEAPON1` | Water Ball | guided | 400 | 790 |
| `ZONAMOE` | `WEAPON1` | Bite | melee | 504 | 10000 |
| `ZONORC` | `WEAPON1` | South Paw Sally | melee | 45 | 999 |
| `ZONSHAM` | `WEAPON1` | lightning | line of sight | 407 | 626 |
| `ZONHURT` | `WEAPON2` | Lightning Ball | guided | 500 | 2031 |
| `ZONHUNT` | `WEAPON2` | Lightning Ball | guided | 500 | 1455 |
| `ZONDRAG` | `WEAPON2` | Lightning Ball | guided | 750 | 774 |
| `ZONHURT` | `WEAPON3` | Wind Wave | remote effect | 60 | 2000 |
| `ZONHUNT` | `WEAPON3` | Wind Wave | remote effect | 150 | 5000 |
| `ZONDRAG` | `WEAPON3` | Shockring | remote effect | 450 | 2400 |

## Creon weapons

30 weapon definitions.

| Owner | Slot | Display name | Type | Range | Damage |
|-------|------|--------------|------|------:|-------:|
| `CREGATL` | `WEAPON1` | Arrow | ballistic | 600 | 295 |
| `CRESTER` | `WEAPON1` | Cannon | ballistic | 550 | 1293 |
| `CRETORT` | `WEAPON1` | Cannonball | ballistic | 805 | 432 |
| `CREAUTO` | `WEAPON1` | Sword | melee | 300 | 405 |
| `CREBEAS` | `WEAPON1` | Cannon | ballistic | 620 | 400 |
| `CRESUBM` | `WEAPON1` | Marine Mortar | ballistic | 750 | 635 |
| `CREBOMB` | `WEAPON1` | Cannonball | ballistic | 705 | 441 |
| `CRECHIE` | `WEAPON1` | Taser | line of sight | 450 | 1000 |
| `CREAERI` | `WEAPON1` | anti-air arrows | ballistic | 450 | 481 |
| `CREIRON` | `WEAPON1` | cannon | ballistic | 430 | 1288 |
| `CREDRAG` | `WEAPON1` | Blue Flame | line of sight | 600 | 821 |
| `CRESHOC` | `WEAPON1` | Taser | line of sight | 400 | 752 |
| `CRESAGE` | `WEAPON1` | Blue Flame | line of sight | 255 | 610 |
| `CREFIRE` | `WEAPON1` | Real fire | line of sight | 345 | 610 |
| `CREGOD` | `WEAPON1` | Supernatural Staff | melee | 1000 | 10000 |
| `CREMECH` | `WEAPON1` | Taser | line of sight | 410 | 248 |
| `CREPRIS` | `WEAPON1` | Lightbeam | line of sight | 1478 | 1052 |
| `CRECHIE` | `WEAPON2` | Freeze Blast | line of sight | 450 | 1 |
| `CREIRON` | `WEAPON2` | cannon | ballistic | 370 | 688 |
| `CREAERI` | `WEAPON2` | cannon | ballistic | 500 | 2070 |
| `CREMECH` | `WEAPON2` | Freeze Beam | line of sight | 410 | 1 |
| `CREGOD` | `WEAPON2` | Earthquakes | remote effect | 500 | 5000 |
| `CRESAGE` | `WEAPON2` | Mortar | ballistic | 1200 | 1207 |
| `CREDRAG` | `WEAPON2` | Freezing Breath | line of sight | 500 | 1 |
| `CREBEAS` | `WEAPON2` | Beast Claws | melee | 300 | 999 |
| `CREGOD` | `WEAPON3` | Ice Storms | remote effect | 500 | 5000 |
| `CREDRAG` | `WEAPON3` | Freezing Storm | remote effect | 290 | 1 |
| `CRESAGE` | `WEAPON3` | Energy Blast | remote effect | 120 | 5000 |
| `CRECHIE` | `WEAPON3` | Long Term Stun | line of sight | 450 | 1000 |
| `CREAERI` | `WEAPON3` | cannon | ballistic | 500 | 2070 |

## Monsters weapons

6 weapon definitions.

| Owner | Slot | Display name | Type | Range | Damage |
|-------|------|--------------|------|------:|-------:|
| `MONBOAR` | `WEAPON1` | Tusks | melee | 250 | 305 |
| `MONDEV` | `WEAPON1` | Arms | melee | 30 | 460 |
| `MONELEM` | `WEAPON1` | Water Ball | ballistic | 790 | 1031 |
| `MONGHOUL` | `WEAPON1` | Claws | melee | 50 | 284 |
| `MONMUM` | `WEAPON1` | Fist | melee | 300 | 1784 |
| `MONPIRAN` | `WEAPON1` | Teeth | melee | 100 | 800 |

## Wildlife weapons

2 weapon definitions.

| Owner | Slot | Display name | Type | Range | Damage |
|-------|------|--------------|------|------:|-------:|
| `LIFSABER` | `WEAPON1` | Claws | melee | 250 | 105 |
| `LIFWOLF` | `WEAPON1` | Claws | melee | 250 | 105 |

## NPCs weapons

16 weapon definitions.

| Owner | Slot | Display name | Type | Range | Damage |
|-------|------|--------------|------|------:|-------:|
| `NPCAYLA` | `WEAPON1` | Area Mind Control | remote effect | 90 | 1 |
| `NPCBEG2` | `WEAPON1` | Sword | melee | 30 | 230 |
| `NPCBOTL` | `WEAPON1` | Cannon | ballistic | 1455 | 1850 |
| `NPCDERN` | `WEAPON1` | Staff | melee | 50 | 501 |
| `NPCEMEN` | `WEAPON1` | Dagger | melee | 30 | 305 |
| `NPCFARM2` | `WEAPON1` | Sword | melee | 30 | 230 |
| `NPCHEKET` | `WEAPON1` | Dagger | ballistic | 500 | 1402 |
| `NPCHUNT` | `WEAPON1` | Hoe | melee | 30 | 160 |
| `NPCJOR` | `WEAPON1` | Sword | melee | 250 | 405 |
| `NPCJOR2` | `WEAPON1` | Sword | melee | 250 | 405 |
| `NPCLEIM` | `WEAPON1` | Sword | melee | 30 | 380 |
| `NPCPEAS2` | `WEAPON1` | Sword | melee | 30 | 230 |
| `NPCPOW2` | `WEAPON1` | Chains | melee | 80 | 615 |
| `NPCRIXX` | `WEAPON1` | Bow and Arrows | ballistic | 450 | 913 |
| `NPCSAIL` | `WEAPON1` | Gibberish | melee | 10 | 1 |
| `NPCTRIBE` | `WEAPON1` | Axe | melee | 25 | 405 |

---

## Used-by cross-reference

Each weapon-bearing unit and its `[WEAPONn]` sections, alphabetised.

| Owner unit | Weapons (slot → display name) |
|------------|------------------------------|
| `ARAARCH` | `WEAPON1 — Bow and Arrows` |
| `ARAAT` | `WEAPON1 — Arrow`, `WEAPON2 — Arrow` |
| `ARABOW` | `WEAPON1 — Standard Arrow`, `WEAPON2 — Tracking Arrow`, `WEAPON3 — Paralyze Arrow` |
| `ARABROAD` | `WEAPON1 — Sword` |
| `ARABUILD` | `WEAPON1 — Hammer of the Masonic Temple` |
| `ARACAN` | `WEAPON1 — Cannon` |
| `ARADRAG` | `WEAPON1 — Fire Breath`, `WEAPON2 — Fire Ball`, `WEAPON3 — Earthquake` |
| `ARAGOD` | `WEAPON1 — Magical Sword`, `WEAPON2 — Earthquake` |
| `ARAGREN` | `WEAPON1 — Explosive`, `WEAPON2 — Incendiary`, `WEAPON3 — Stun` |
| `ARAKING` | `WEAPON1 — Lightning`, `WEAPON2 — Meteor`, `WEAPON3 — Earthen Wave` |
| `ARAKNIGH` | `WEAPON1 — Flail` |
| `ARAPAL` | `WEAPON1 — Sword` |
| `ARAPRIES` | `WEAPON1 — Earthquake`, `WEAPON2 — Hail Shower`, `WEAPON3 — Turn To Stone` |
| `ARAPULT` | `WEAPON1 — Cannonball` |
| `ARASIEGE` | `WEAPON1 — Mounted Ballista`, `WEAPON2 — Anti-Air Arrows` |
| `ARASMITH` | `WEAPON1 — Hammer` |
| `ARASPY` | `WEAPON1 — Deadly Dagger` |
| `ARASSH` | `WEAPON1 — ARASSH Cannonballs` |
| `ARASWORD` | `WEAPON1 — Sword` |
| `ARATRANS` | `WEAPON1 — Anti-Air Arrows` |
| `ARATRE` | `WEAPON1 — Cannon` |
| `ARAWAR` | `WEAPON1 — cannon` |
| `CREAERI` | `WEAPON1 — anti-air arrows`, `WEAPON2 — cannon`, `WEAPON3 — cannon` |
| `CREAUTO` | `WEAPON1 — Sword` |
| `CREBEAS` | `WEAPON1 — Cannon`, `WEAPON2 — Beast Claws` |
| `CREBOMB` | `WEAPON1 — Cannonball` |
| `CRECHIE` | `WEAPON1 — Taser`, `WEAPON2 — Freeze Blast`, `WEAPON3 — Long Term Stun` |
| `CREDRAG` | `WEAPON1 — Blue Flame`, `WEAPON2 — Freezing Breath`, `WEAPON3 — Freezing Storm` |
| `CREFIRE` | `WEAPON1 — Real fire` |
| `CREGATL` | `WEAPON1 — Arrow` |
| `CREGOD` | `WEAPON1 — Supernatural Staff`, `WEAPON2 — Earthquakes`, `WEAPON3 — Ice Storms` |
| `CREIRON` | `WEAPON1 — cannon`, `WEAPON2 — cannon` |
| `CREMECH` | `WEAPON1 — Taser`, `WEAPON2 — Freeze Beam` |
| `CREPRIS` | `WEAPON1 — Lightbeam` |
| `CRESAGE` | `WEAPON1 — Blue Flame`, `WEAPON2 — Mortar`, `WEAPON3 — Energy Blast` |
| `CRESHOC` | `WEAPON1 — Taser` |
| `CRESTER` | `WEAPON1 — Cannon` |
| `CRESUBM` | `WEAPON1 — Marine Mortar` |
| `CRETORT` | `WEAPON1 — Cannonball` |
| `LIFSABER` | `WEAPON1 — Claws` |
| `LIFWOLF` | `WEAPON1 — Claws` |
| `MONBOAR` | `WEAPON1 — Tusks` |
| `MONDEV` | `WEAPON1 — Arms` |
| `MONELEM` | `WEAPON1 — Water Ball` |
| `MONGHOUL` | `WEAPON1 — Claws` |
| `MONMUM` | `WEAPON1 — Fist` |
| `Monpiran` | `WEAPON1 — Teeth` |
| `NPCAYLA` | `WEAPON1 — Area Mind Control` |
| `NPCBEG2` | `WEAPON1 — Sword` |
| `NPCBOTL` | `WEAPON1 — Cannon` |
| `NPCDERN` | `WEAPON1 — Staff` |
| `NPCEMEN` | `WEAPON1 — Dagger` |
| `NPCFARM2` | `WEAPON1 — Sword` |
| `NPCHEKET` | `WEAPON1 — Dagger` |
| `NPCHUNT` | `WEAPON1 — Hoe` |
| `NPCJOR` | `WEAPON1 — Sword` |
| `NPCJOR2` | `WEAPON1 — Sword` |
| `NPCLEIM` | `WEAPON1 — Sword` |
| `NPCPEAS2` | `WEAPON1 — Sword` |
| `NPCPOW2` | `WEAPON1 — Chains` |
| `NPCRIXX` | `WEAPON1 — Bow and Arrows` |
| `NPCSAIL` | `WEAPON1 — Gibberish` |
| `NPCTRIBE` | `WEAPON1 — Axe` |
| `TARANG` | `WEAPON1 — Death Sword`, `WEAPON2 — Fire Bomb`, `WEAPON3 — Wrath` |
| `TARARCH` | `WEAPON1 — Flame Arrow` |
| `TARBEAK` | `WEAPON1 — Egg Bomb` |
| `TARBLACK` | `WEAPON1 — Bow and Arrows` |
| `TARCAGE` | `WEAPON1 — fireball` |
| `TARCAN` | `WEAPON1 — Fireball` |
| `TARCSHIP` | `WEAPON1 — Fire Ball` |
| `TARDEMON` | `WEAPON1 — Sword` |
| `TARDRAG` | `WEAPON1 — Fire Breath`, `WEAPON2 — Fire Ball`, `WEAPON3 — Ring of Fire` |
| `TARFIRE` | `WEAPON1 — Fire Ball of Gloom` |
| `TARGOD` | `WEAPON1 — Claws of Belial`, `WEAPON2 — Fire Vortex` |
| `TARHEL` | `WEAPON1 — Fire Ball`, `WEAPON2 — Guided Fire Ball`, `WEAPON3 — Fire Wave` |
| `TARKAM` | `WEAPON1 — Bite` |
| `TARKNIGH` | `WEAPON1 — fire_breath` |
| `TARLICH` | `WEAPON1 — Death Aura` |
| `TARMAGE` | `WEAPON1 — Death Breath`, `WEAPON2 — Fire Swirl`, `WEAPON3 — Fire Storm` |
| `TARMIND` | `WEAPON1 — Individual Mind Control`, `WEAPON2 — Area Mind Control` |
| `TARNECRO` | `WEAPON1 — Fire Ball`, `WEAPON2 — Guided Fire Ball`, `WEAPON3 — Fire Wave` |
| `TARPRIE2` | `WEAPON1 — Lightning`, `WEAPON2 — Ball Lightning`, `WEAPON3 — Fire Bomb` |
| `TARPRIES` | `WEAPON1 — Lightning`, `WEAPON2 — Ball Lightning`, `WEAPON3 — Fire Bomb` |
| `TARSH` | `WEAPON1 — lightning` |
| `TARSHIP` | `WEAPON1 — Ghost Cannon` |
| `TARSPOUT` | `WEAPON1 — Real fire` |
| `TARTROOP` | `WEAPON1 — Mean Swordy` |
| `TARWITCH` | `WEAPON1 — Tornado`, `WEAPON2 — Thunderbolt`, `WEAPON3 — Ice Storm` |
| `TARZOM` | `WEAPON1 — Knuckle Samwich` |
| `VERARCH` | `WEAPON1 — Bolt` |
| `VERAT` | `WEAPON1 — Arrow`, `WEAPON2 — Arrow` |
| `VERBAL` | `WEAPON1 — Bolt` |
| `VERBALL` | `WEAPON1 — dropped cannonball of love`, `WEAPON2 — anti-air arrows` |
| `VERBERS` | `WEAPON1 — Axe/Sword` |
| `VERCEN` | `WEAPON1 — Bow and Arrows` |
| `VERCRUS` | `WEAPON1 — Sword` |
| `VERDRAG` | `WEAPON1 — Fire Breath`, `WEAPON2 — Water Ball`, `WEAPON3 — Tsunami` |
| `VERFLAG` | `WEAPON1 — Bow and Arrows` |
| `VERFLTWR` | `WEAPON1 — harpoon` |
| `VERGOD` | `WEAPON1 — Trident of the Angel`, `WEAPON2 — Water Vortex` |
| `VERHARP` | `WEAPON1 — harpoon` |
| `VERKNIGH` | `WEAPON1 — Spear` |
| `VERLIGHT` | `WEAPON1 — Flame Beam` |
| `VERLIHR` | `WEAPON1 — Water Ball` |
| `VERMAGE` | `WEAPON1 — Water Ball`, `WEAPON2 — Water Burst`, `WEAPON3 — Water Blast` |
| `VERMAN` | `WEAPON1 — cannon` |
| `VERMER` | `WEAPON1 — Trident` |
| `VERMORT` | `WEAPON1 — Mortar` |
| `VERMUSK` | `WEAPON1 — Musket` |
| `VERPULT` | `WEAPON1 — Rocky in the Sky` |
| `VERSCOUT` | `WEAPON1 — arrow` |
| `VERSWORD` | `WEAPON1 — Sword` |
| `VERTOWER` | `WEAPON1 — Cannon` |
| `VERTRANS` | `WEAPON1 — Arrow` |
| `VERTRE` | `WEAPON1 — trebuchet` |
| `ZONAMOE` | `WEAPON1 — Bite` |
| `ZONBAR` | `WEAPON1 — Teeth` |
| `ZONBASIL` | `WEAPON1 — Individual Turn To Stone` |
| `ZONDRAG` | `WEAPON1 — Fire Breath`, `WEAPON2 — Lightning Ball`, `WEAPON3 — Shockring` |
| `ZONDRAKE` | `WEAPON1 — Fire Breath` |
| `ZONFLIES` | `WEAPON1 — lightning` |
| `ZONGIANT` | `WEAPON1 — Flying Stones` |
| `ZONGLYPH` | `WEAPON1 — lightning` |
| `ZONGOB` | `WEAPON1 — Dead Guy Bone` |
| `ZONGOD` | `WEAPON1 — Hurricane` |
| `ZONGRYP` | `WEAPON1 — Throwing spear` |
| `ZONHAND` | `WEAPON1 — Whip` |
| `ZONHARP` | `WEAPON1 — Individual Mind Control` |
| `ZONHUNT` | `WEAPON1 — Lightning`, `WEAPON2 — Lightning Ball`, `WEAPON3 — Wind Wave` |
| `ZONHURT` | `WEAPON1 — Lightning`, `WEAPON2 — Lightning Ball`, `WEAPON3 — Wind Wave` |
| `ZONKRAK` | `WEAPON1 — Water Ball` |
| `ZONLORD` | `WEAPON1 — bolo` |
| `ZONORC` | `WEAPON1 — South Paw Sally` |
| `ZONSHAM` | `WEAPON1 — lightning` |
| `ZONSWAMP` | `WEAPON1 — Claws` |
| `ZONTROLL` | `WEAPON1 — Axe Thingy` |
| `ZONWOLF` | `WEAPON1 — Blade` |
| `ZONWOLF2` | `WEAPON1 — Bite` |
| `tarhand` | `WEAPON1 — Swinging Melee` |
| `zonspide` | `WEAPON1 — Claws` |
| `zonter` | `WEAPON1 — spear` |

