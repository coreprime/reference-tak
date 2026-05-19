# Reference — TA: Kingdoms Unit IDs

Every unit definition shipped in *Total Annihilation: Kingdoms* (base
game + *Iron Plague* expansion), extracted directly from the
flattened install's `units/*.fbi`. Counts as of the GoG release:
**203 units total** across 8 side(s).

Each row's `Code` is the unit's `unitname=` (uppercased — the lookup
key the rest of the game's data refers to). TA:K uses 3-letter side
prefixes: ARA = Aramon, TAR = Taros, VER = Veruna, ZON = Zhon,
CRE = Creon (Iron Plague), plus MON/LIF/NPC for monsters, wildlife,
and campaign NPCs.

Cost is in **mogrium** (TA:K's single combined resource). Weapons
are listed by their inline `[WEAPONn]` `name=` field, comma-separated.
Each row's portrait is the 64×48 JPG from `anims/buildpic/<unitname>.jpg`
in the install, copied verbatim into [`img/tak-units/`](img/tak-units/).

See the kbot docs:
- [FBI field dictionary](https://github.com/coreprime/kbot/blob/main/docs/formats/tdf.md#appendix-a--fbi-field-dictionary)
  (TA-focused but the parser is shared)
- [TA: Kingdoms research notes](https://github.com/coreprime/kbot/blob/main/docs/formats/takmap.md)

> [!TIP]
> **To regenerate this page**, run `kbot document --game takingdoms`
> (or `task document-tak`) from a kbot checkout.

## Contents

- [Aramon](#ara)
  - [Monarch / leader](#ara---monarch--leader)
  - [Builder units](#ara---builder-units)
  - [Buildings & fortifications](#ara---buildings--fortifications)
  - [Magic users (mages, priests, necromancers)](#ara---magic-users-mages-priests-necromancers)
  - [Siege weapons](#ara---siege-weapons)
  - [Flying units](#ara---flying-units)
  - [Naval units](#ara---naval-units)
  - [Infantry & soldiers](#ara---infantry--soldiers)
  - [Other](#ara---other)
- [Taros](#tar)
  - [Monarch / leader](#tar---monarch--leader)
  - [Builder units](#tar---builder-units)
  - [Buildings & fortifications](#tar---buildings--fortifications)
  - [Magic users (mages, priests, necromancers)](#tar---magic-users-mages-priests-necromancers)
  - [Flying units](#tar---flying-units)
  - [Naval units](#tar---naval-units)
  - [Infantry & soldiers](#tar---infantry--soldiers)
  - [Other](#tar---other)
- [Veruna](#ver)
  - [Monarch / leader](#ver---monarch--leader)
  - [Builder units](#ver---builder-units)
  - [Buildings & fortifications](#ver---buildings--fortifications)
  - [Magic users (mages, priests, necromancers)](#ver---magic-users-mages-priests-necromancers)
  - [Siege weapons](#ver---siege-weapons)
  - [Flying units](#ver---flying-units)
  - [Naval units](#ver---naval-units)
  - [Infantry & soldiers](#ver---infantry--soldiers)
  - [Other](#ver---other)
- [Zhon](#zon)
  - [Monarch / leader](#zon---monarch--leader)
  - [Builder units](#zon---builder-units)
  - [Buildings & fortifications](#zon---buildings--fortifications)
  - [Magic users (mages, priests, necromancers)](#zon---magic-users-mages-priests-necromancers)
  - [Flying units](#zon---flying-units)
  - [Naval units](#zon---naval-units)
  - [Infantry & soldiers](#zon---infantry--soldiers)
  - [Other](#zon---other)
- [Creon](#cre)
  - [Monarch / leader](#cre---monarch--leader)
  - [Builder units](#cre---builder-units)
  - [Buildings & fortifications](#cre---buildings--fortifications)
  - [Magic users (mages, priests, necromancers)](#cre---magic-users-mages-priests-necromancers)
  - [Flying units](#cre---flying-units)
  - [Naval units](#cre---naval-units)
  - [Infantry & soldiers](#cre---infantry--soldiers)
  - [Other](#cre---other)
- [Monsters](#mon)
  - [Naval units](#mon---naval-units)
  - [Infantry & soldiers](#mon---infantry--soldiers)
- [Wildlife](#lif)
  - [Infantry & soldiers](#lif---infantry--soldiers)
  - [Other](#lif---other)
- [NPCs](#npc)
  - [Naval units](#npc---naval-units)
  - [Infantry & soldiers](#npc---infantry--soldiers)
  - [Other](#npc---other)

---

## ARA — Aramon

**Aramon** — 33 units across 9 categories.


### ARA — Monarch / leader

1 unit.

| | Code | Name | Description | TEDClass | Cost (mogrium) | HP | Weapons |
|:-:|------|------|-------------|----------|---------------:|---:|---------|
| <img src="img/tak-units/araking.jpg" width="128" alt="Elsin" title="ARAKING" /> | `ARAKING` | Elsin | Aramon | Aramon | 100000 | 16000 | Lightning, Meteor, Earthen Wave |


### ARA — Builder units

4 units.

| | Code | Name | Description | TEDClass | Cost (mogrium) | HP | Weapons |
|:-:|------|------|-------------|----------|---------------:|---:|---------|
| <img src="img/tak-units/arabuild.jpg" width="128" alt="Mage Builder" title="ARABUILD" /> | `ARABUILD` | Mage Builder | Aramon | Aramon | 443 | 1703 | Hammer of the Masonic Temple |
| <img src="img/tak-units/araprie2.jpg" width="128" alt="Acolyte of Anu" title="ARAPRIE2" /> | `ARAPRIE2` | Acolyte of Anu | Aramon | Aramon | 5917 | 2300 | — |
| <img src="img/tak-units/arapries.jpg" width="128" alt="Acolyte" title="ARAPRIES" /> | `ARAPRIES` | Acolyte | Aramon | Aramon | 5917 | 2300 | Earthquake, Hail Shower, Turn To Stone |
| <img src="img/tak-units/arafly.jpg" width="128" alt="Flying Builder" title="arafly" /> | `arafly` | Flying Builder | Aramon | Aramon | 2529 | 2503 | — |


### ARA — Buildings & fortifications

5 units.

| | Code | Name | Description | TEDClass | Cost (mogrium) | HP | Weapons |
|:-:|------|------|-------------|----------|---------------:|---:|---------|
| <img src="img/tak-units/aracastl.jpg" width="128" alt="Keep" title="ARACASTL" /> | `ARACASTL` | Keep | Aramon | Aramon | 9204 | 25116 | — |
| <img src="img/tak-units/arakeep.jpg" width="128" alt="Barracks" title="ARAKEEP" /> | `ARAKEEP` | Barracks | Aramon | Aramon | 1955 | 17162 | — |
| <img src="img/tak-units/aralode.jpg" width="128" alt="Lodestone" title="ARALODE" /> | `ARALODE` | Lodestone | Aramon | Aramon | 280 | 5680 | — |
| <img src="img/tak-units/arangate.jpg" width="128" alt="Gate" title="ARANGATE" /> | `ARANGATE` | Gate | Aramon | Aramon | 200 | 16145 | — |
| <img src="img/tak-units/arawall.jpg" width="128" alt="Wall" title="ARAWALL" /> | `ARAWALL` | Wall | Aramon | Aramon | 75 | 4000 | — |


### ARA — Magic users (mages, priests, necromancers)

2 units.

| | Code | Name | Description | TEDClass | Cost (mogrium) | HP | Weapons |
|:-:|------|------|-------------|----------|---------------:|---:|---------|
| <img src="img/tak-units/aradrag.jpg" width="128" alt="Gold Dragon" title="ARADRAG" /> | `ARADRAG` | Gold Dragon | Aramon | Aramon | 43944 | 23999 | Fire Breath, Fire Ball, Earthquake |
| <img src="img/tak-units/aragod.jpg" width="128" alt="Avatar of Anu" title="ARAGOD" /> | `ARAGOD` | Avatar of Anu | Aramon | Aramon | 100000 | 28999 | Magical Sword, Earthquake |


### ARA — Siege weapons

2 units.

| | Code | Name | Description | TEDClass | Cost (mogrium) | HP | Weapons |
|:-:|------|------|-------------|----------|---------------:|---:|---------|
| <img src="img/tak-units/arassh.jpg" width="128" alt="Stronghold" title="ARASSH" /> | `ARASSH` | Stronghold | Aramon | Aramon | 7258 | 18500 | ARASSH Cannonballs |
| <img src="img/tak-units/aratre.jpg" width="128" alt="Trebuchet" title="ARATRE" /> | `ARATRE` | Trebuchet | Aramon | Aramon | 11194 | 2975 | Cannon |


### ARA — Flying units

1 unit.

| | Code | Name | Description | TEDClass | Cost (mogrium) | HP | Weapons |
|:-:|------|------|-------------|----------|---------------:|---:|---------|
| <img src="img/tak-units/arafast.jpg" width="128" alt="Spyhawk" title="arafast" /> | `arafast` | Spyhawk | Aramon | Aramon | 266 | 20 | — |


### ARA — Naval units

2 units.

| | Code | Name | Description | TEDClass | Cost (mogrium) | HP | Weapons |
|:-:|------|------|-------------|----------|---------------:|---:|---------|
| <img src="img/tak-units/aratrans.jpg" width="128" alt="Ark" title="ARATRANS" /> | `ARATRANS` | Ark | Aramon | Aramon | 4131 | 6111 | Anti-Air Arrows |
| <img src="img/tak-units/arawar.jpg" width="128" alt="War Galley" title="ARAWAR" /> | `ARAWAR` | War Galley | Aramon | Aramon | 2319 | 4527 | cannon |


### ARA — Infantry & soldiers

13 units.

| | Code | Name | Description | TEDClass | Cost (mogrium) | HP | Weapons |
|:-:|------|------|-------------|----------|---------------:|---:|---------|
| <img src="img/tak-units/araarch.jpg" width="128" alt="Archer" title="ARAARCH" /> | `ARAARCH` | Archer | Aramon | Aramon | 325 | 1100 | Bow and Arrows |
| <img src="img/tak-units/araat.jpg" width="128" alt="Watch Tower" title="ARAAT" /> | `ARAAT` | Watch Tower | Aramon | Aramon | 2751 | 4700 | Arrow, Arrow |
| <img src="img/tak-units/arabow.jpg" width="128" alt="Mage Archer" title="ARABOW" /> | `ARABOW` | Mage Archer | Aramon | Aramon | 977 | 1350 | Standard Arrow, Tracking Arrow, Paralyze Arrow |
| <img src="img/tak-units/arabroad.jpg" width="128" alt="Barbarian" title="ARABROAD" /> | `ARABROAD` | Barbarian | Aramon | Aramon | 695 | 3471 | Sword |
| <img src="img/tak-units/aracan.jpg" width="128" alt="Cannoneer" title="ARACAN" /> | `ARACAN` | Cannoneer | Aramon | Aramon | 2009 | 2200 | Cannon |
| <img src="img/tak-units/aragren.jpg" width="128" alt="Grenadier" title="ARAGREN" /> | `ARAGREN` | Grenadier | Aramon | Aramon | 2874 | 2349 | Explosive, Incendiary, Stun |
| <img src="img/tak-units/araknigh.jpg" width="128" alt="Horseman" title="ARAKNIGH" /> | `ARAKNIGH` | Horseman | Aramon | Aramon | 665 | 4050 | Flail |
| <img src="img/tak-units/arapal.jpg" width="128" alt="Knight" title="ARAPAL" /> | `ARAPAL` | Knight | Aramon | Aramon | 1142 | 5911 | Sword |
| <img src="img/tak-units/arapult.jpg" width="128" alt="Catapult" title="ARAPULT" /> | `ARAPULT` | Catapult | Aramon | Aramon | 751 | 1400 | Cannonball |
| <img src="img/tak-units/arasiege.jpg" width="128" alt="Rolling Tower" title="ARASIEGE" /> | `ARASIEGE` | Rolling Tower | Aramon | Aramon | 10225 | 16000 | Mounted Ballista, Anti-Air Arrows |
| <img src="img/tak-units/arasmith.jpg" width="128" alt="Titan" title="ARASMITH" /> | `ARASMITH` | Titan | Aramon | Aramon | 1344 | 3999 | Hammer |
| <img src="img/tak-units/araspy.jpg" width="128" alt="Assassin" title="ARASPY" /> | `ARASPY` | Assassin | Aramon | Aramon | 2509 | 500 | Deadly Dagger |
| <img src="img/tak-units/arasword.jpg" width="128" alt="Swordsman" title="ARASWORD" /> | `ARASWORD` | Swordsman | Aramon | Aramon | 285 | 2500 | Sword |


### ARA — Other

3 units.

| | Code | Name | Description | TEDClass | Cost (mogrium) | HP | Weapons |
|:-:|------|------|-------------|----------|---------------:|---:|---------|
| <img src="img/tak-units/aramana.jpg" width="128" alt="Divine Lodestone" title="ARAMANA" /> | `ARAMANA` | Divine Lodestone | Aramon | Aramon | 8564 | 15092 | — |
| — | `ARANULL` | Null | Aramon | Aramon | 11 | 1000 | — |
| <img src="img/tak-units/npcayla.jpg" width="128" alt="Ayla" title="NPCAYLA" /> | `NPCAYLA` | Ayla | Mission | Mission | 10 | 2840 | Area Mind Control |

---

## TAR — Taros

**Taros** — 38 units across 8 categories.


### TAR — Monarch / leader

3 units.

| | Code | Name | Description | TEDClass | Cost (mogrium) | HP | Weapons |
|:-:|------|------|-------------|----------|---------------:|---:|---------|
| <img src="img/tak-units/tarnecro.jpg" width="128" alt="Lokken" title="TARNECR2" /> | `TARNECR2` | Lokken | Taros | Taros | 100000 | 28000 | — |
| <img src="img/tak-units/tarnecro.jpg" width="128" alt="Lokken" title="TARNECRO" /> | `TARNECRO` | Lokken | Taros | Taros | 10 | 16000 | Fire Ball, Guided Fire Ball, Fire Wave |
| <img src="img/tak-units/tarhand.jpg" width="128" alt="Dark Hand" title="tarhand" /> | `tarhand` | Dark Hand | Taros | Taros | 3693 | 7544 | Swinging Melee |


### TAR — Builder units

3 units.

| | Code | Name | Description | TEDClass | Cost (mogrium) | HP | Weapons |
|:-:|------|------|-------------|----------|---------------:|---:|---------|
| <img src="img/tak-units/tarprie2.jpg" width="128" alt="Darkest Priest" title="TARPRIE2" /> | `TARPRIE2` | Darkest Priest | Taros | Taros | 10 | 4000 | Lightning, Ball Lightning, Fire Bomb |
| <img src="img/tak-units/tarpries.jpg" width="128" alt="Dark Priest" title="TARPRIES" /> | `TARPRIES` | Dark Priest | Taros | Taros | 6552 | 4000 | Lightning, Ball Lightning, Fire Bomb |
| <img src="img/tak-units/tartb.jpg" width="128" alt="Dark Mason" title="TARTB" /> | `TARTB` | Dark Mason | Taros | Taros | 615 | 1200 | — |


### TAR — Buildings & fortifications

4 units.

| | Code | Name | Description | TEDClass | Cost (mogrium) | HP | Weapons |
|:-:|------|------|-------------|----------|---------------:|---:|---------|
| <img src="img/tak-units/tarcastl.jpg" width="128" alt="Cabal" title="TARCASTL" /> | `TARCASTL` | Cabal | Taros | Taros | 1688 | 16558 | — |
| <img src="img/tak-units/tarngate.jpg" width="128" alt="Gate" title="TARNGATE" /> | `TARNGATE` | Gate | Taros | Taros | 421 | 15666 | — |
| <img src="img/tak-units/tarwall.jpg" width="128" alt="Wall" title="TARWALL" /> | `TARWALL` | Wall | Taros | Taros | 109 | 4000 | — |
| <img src="img/tak-units/tarlode.jpg" width="128" alt="Lodestone" title="tarlode" /> | `tarlode` | Lodestone | Taros | Taros | 299 | 5680 | — |


### TAR — Magic users (mages, priests, necromancers)

8 units.

| | Code | Name | Description | TEDClass | Cost (mogrium) | HP | Weapons |
|:-:|------|------|-------------|----------|---------------:|---:|---------|
| <img src="img/tak-units/tarang.jpg" width="128" alt="Fallen Angel" title="TARANG" /> | `TARANG` | Fallen Angel | Taros | Taros | 31604 | 4250 | Death Sword, Fire Bomb, Wrath |
| <img src="img/tak-units/tardrag.jpg" width="128" alt="Black Dragon" title="TARDRAG" /> | `TARDRAG` | Black Dragon | Taros | Taros | 44587 | 23946 | Fire Breath, Fire Ball, Ring of Fire |
| <img src="img/tak-units/targod.jpg" width="128" alt="Spawn of Belial" title="TARGOD" /> | `TARGOD` | Spawn of Belial | Taros | Taros | 100000 | 29999 | Claws of Belial, Fire Vortex |
| — | `TARHEL` | Heligrin | Taros | Taros | 100000 | 12400 | Fire Ball, Guided Fire Ball, Fire Wave |
| <img src="img/tak-units/tarknigh.jpg" width="128" alt="Sky Knight" title="TARKNIGH" /> | `TARKNIGH` | Sky Knight | Taros | Taros | 3221 | 4400 | fire_breath |
| <img src="img/tak-units/tarmage.jpg" width="128" alt="Fire Mage" title="TARMAGE" /> | `TARMAGE` | Fire Mage | Taros | Taros | 2308 | 3500 | Death Breath, Fire Swirl, Fire Storm |
| <img src="img/tak-units/tarmind.jpg" width="128" alt="Mind Mage" title="TARMIND" /> | `TARMIND` | Mind Mage | Taros | Taros | 2947 | 3800 | Individual Mind Control, Area Mind Control |
| <img src="img/tak-units/tarwitch.jpg" width="128" alt="Weather Witch" title="TARWITCH" /> | `TARWITCH` | Weather Witch | Taros | Taros | 1403 | 1000 | Tornado, Thunderbolt, Ice Storm |


### TAR — Flying units

2 units.

| | Code | Name | Description | TEDClass | Cost (mogrium) | HP | Weapons |
|:-:|------|------|-------------|----------|---------------:|---:|---------|
| <img src="img/tak-units/tarbeak.jpg" width="128" alt="Iron Beak" title="TARBEAK" /> | `TARBEAK` | Iron Beak | Taros | Taros | 1863 | 920 | Egg Bomb |
| <img src="img/tak-units/targarg.jpg" width="128" alt="Gargoyle" title="TARGARG" /> | `TARGARG` | Gargoyle | Taros | Taros | 185 | 143 | — |


### TAR — Naval units

3 units.

| | Code | Name | Description | TEDClass | Cost (mogrium) | HP | Weapons |
|:-:|------|------|-------------|----------|---------------:|---:|---------|
| <img src="img/tak-units/npcbotl.jpg" width="128" alt="Sea Shadow" title="NPCBOTL" /> | `NPCBOTL` | Sea Shadow | Mission | Mission | 10 | 6800 | Cannon |
| <img src="img/tak-units/tarcship.jpg" width="128" alt="Cult of Lokken Ship" title="TARCSHIP" /> | `TARCSHIP` | Cult of Lokken Ship | Taros | Taros | 10000 | 29000 | Fire Ball |
| <img src="img/tak-units/tarship.jpg" width="128" alt="Ghost Ship" title="TARSHIP" /> | `TARSHIP` | Ghost Ship | Taros | Taros | 804 | 2300 | Ghost Cannon |


### TAR — Infantry & soldiers

12 units.

| | Code | Name | Description | TEDClass | Cost (mogrium) | HP | Weapons |
|:-:|------|------|-------------|----------|---------------:|---:|---------|
| <img src="img/tak-units/tararch.jpg" width="128" alt="Skeleton Archer" title="TARARCH" /> | `TARARCH` | Skeleton Archer | Taros | Taros | 677 | 900 | Flame Arrow |
| <img src="img/tak-units/tarblack.jpg" width="128" alt="Black Knight" title="TARBLACK" /> | `TARBLACK` | Black Knight | Taros | Taros | 722 | 1700 | Bow and Arrows |
| <img src="img/tak-units/tarcage.jpg" width="128" alt="Caged Demon" title="TARCAGE" /> | `TARCAGE` | Caged Demon | Taros | Taros | 2695 | 4608 | fireball |
| <img src="img/tak-units/tarcan.jpg" width="128" alt="Rictus" title="TARCAN" /> | `TARCAN` | Rictus | Taros | Taros | 3398 | 2400 | Fireball |
| <img src="img/tak-units/tardemon.jpg" width="128" alt="Blade Demon" title="TARDEMON" /> | `TARDEMON` | Blade Demon | Taros | Taros | 1644 | 6500 | Sword |
| <img src="img/tak-units/tarfire.jpg" width="128" alt="Fire Demon" title="TARFIRE" /> | `TARFIRE` | Fire Demon | Taros | Taros | 1189 | 3000 | Fire Ball of Gloom |
| <img src="img/tak-units/tarkam.jpg" width="128" alt="Kamikaze Rat" title="TARKAM" /> | `TARKAM` | Kamikaze Rat | Taros | Taros | 1682 | 10 | Bite |
| <img src="img/tak-units/tarlich.jpg" width="128" alt="Lich" title="TARLICH" /> | `TARLICH` | Lich | Taros | Taros | 744 | 3600 | Death Aura |
| <img src="img/tak-units/tarsh.jpg" width="128" alt="Mage Tower" title="TARSH" /> | `TARSH` | Mage Tower | Taros | Taros | 7951 | 17189 | lightning |
| <img src="img/tak-units/tarspout.jpg" width="128" alt="Fire Spout" title="TARSPOUT" /> | `TARSPOUT` | Fire Spout | Taros | Taros | 944 | 3000 | Real fire |
| <img src="img/tak-units/tartroop.jpg" width="128" alt="Executioner" title="TARTROOP" /> | `TARTROOP` | Executioner | Taros | Taros | 296 | 2611 | Mean Swordy |
| <img src="img/tak-units/tarzom.jpg" width="128" alt="Zombie" title="TARZOM" /> | `TARZOM` | Zombie | Taros | Taros | 156 | 1111 | Knuckle Samwich |


### TAR — Other

3 units.

| | Code | Name | Description | TEDClass | Cost (mogrium) | HP | Weapons |
|:-:|------|------|-------------|----------|---------------:|---:|---------|
| <img src="img/tak-units/tardung.jpg" width="128" alt="Abyss" title="TARDUNG" /> | `TARDUNG` | Abyss | Taros | Taros | 5687 | 23020 | — |
| <img src="img/tak-units/tarhell.jpg" width="128" alt="Temple" title="TARHELL" /> | `TARHELL` | Temple | Taros | Taros | 8251 | 29941 | — |
| <img src="img/tak-units/tarmana.jpg" width="128" alt="Divine Lodestone" title="TARMANA" /> | `TARMANA` | Divine Lodestone | Taros | Taros | 7399 | 15092 | — |

---

## VER — Veruna

**Veruna** — 36 units across 9 categories.


### VER — Monarch / leader

2 units.

| | Code | Name | Description | TEDClass | Cost (mogrium) | HP | Weapons |
|:-:|------|------|-------------|----------|---------------:|---:|---------|
| <img src="img/tak-units/verliege.jpg" width="128" alt="Priestess" title="VERLIEGE" /> | `VERLIEGE` | Priestess | Veruna | Veruna | 505 | 2300 | — |
| <img src="img/tak-units/vermage.jpg" width="128" alt="Kirenna" title="VERMAGE" /> | `VERMAGE` | Kirenna | Veruna | Veruna | 100000 | 14800 | Water Ball, Water Burst, Water Blast |


### VER — Builder units

2 units.

| | Code | Name | Description | TEDClass | Cost (mogrium) | HP | Weapons |
|:-:|------|------|-------------|----------|---------------:|---:|---------|
| <img src="img/tak-units/verflag.jpg" width="128" alt="Flagship" title="VERFLAG" /> | `VERFLAG` | Flagship | Veruna | Veruna | 1237 | 6112 | Bow and Arrows |
| <img src="img/tak-units/verlihr.jpg" width="128" alt="Priest of Lihr" title="VERLIHR" /> | `VERLIHR` | Priest of Lihr | Veruna | Veruna | 5292 | 2755 | Water Ball |


### VER — Buildings & fortifications

6 units.

| | Code | Name | Description | TEDClass | Cost (mogrium) | HP | Weapons |
|:-:|------|------|-------------|----------|---------------:|---:|---------|
| <img src="img/tak-units/vercastl.jpg" width="128" alt="Citadel" title="VERCASTL" /> | `VERCASTL` | Citadel | Veruna | Veruna | 8192 | 28852 | — |
| <img src="img/tak-units/verkeep.jpg" width="128" alt="Enclave" title="VERKEEP" /> | `VERKEEP` | Enclave | Veruna | Veruna | 2116 | 16516 | — |
| <img src="img/tak-units/verngate.jpg" width="128" alt="Gate" title="VERNGATE" /> | `VERNGATE` | Gate | Veruna | Veruna | 399 | 17000 | — |
| <img src="img/tak-units/vertower.jpg" width="128" alt="Bastion" title="VERTOWER" /> | `VERTOWER` | Bastion | Veruna | Veruna | 7255 | 17975 | Cannon |
| <img src="img/tak-units/verwall.jpg" width="128" alt="Wall" title="VERWALL" /> | `VERWALL` | Wall | Veruna | Veruna | 89 | 4000 | — |
| <img src="img/tak-units/verlode.jpg" width="128" alt="Lodestone" title="verlode" /> | `verlode` | Lodestone | Veruna | Veruna | 304 | 5680 | — |


### VER — Magic users (mages, priests, necromancers)

3 units.

| | Code | Name | Description | TEDClass | Cost (mogrium) | HP | Weapons |
|:-:|------|------|-------------|----------|---------------:|---:|---------|
| <img src="img/tak-units/verdrag.jpg" width="128" alt="Sea Dragon" title="VERDRAG" /> | `VERDRAG` | Sea Dragon | Veruna | Veruna | 49287 | 23988 | Fire Breath, Water Ball, Tsunami |
| <img src="img/tak-units/vergod.jpg" width="128" alt="Angel of Lihr" title="VERGOD" /> | `VERGOD` | Angel of Lihr | Veruna | Veruna | 100000 | 28987 | Trident of the Angel, Water Vortex |
| <img src="img/tak-units/verlight.jpg" width="128" alt="Lighthouse" title="VERLIGHT" /> | `VERLIGHT` | Lighthouse | Veruna | Veruna | 3616 | 10302 | Flame Beam |


### VER — Siege weapons

1 unit.

| | Code | Name | Description | TEDClass | Cost (mogrium) | HP | Weapons |
|:-:|------|------|-------------|----------|---------------:|---:|---------|
| <img src="img/tak-units/vertre.jpg" width="128" alt="Trebuchet Ship" title="VERTRE" /> | `VERTRE` | Trebuchet Ship | Veruna | Veruna | 5843 | 3288 | trebuchet |


### VER — Flying units

2 units.

| | Code | Name | Description | TEDClass | Cost (mogrium) | HP | Weapons |
|:-:|------|------|-------------|----------|---------------:|---:|---------|
| <img src="img/tak-units/verball.jpg" width="128" alt="Dirigible" title="VERBALL" /> | `VERBALL` | Dirigible | Veruna | Veruna | 1611 | 4079 | dropped cannonball of love, anti-air arrows |
| <img src="img/tak-units/verpar.jpg" width="128" alt="Parrot" title="verpar" /> | `verpar` | Parrot | Veruna | Veruna | 251 | 20 | — |


### VER — Naval units

4 units.

| | Code | Name | Description | TEDClass | Cost (mogrium) | HP | Weapons |
|:-:|------|------|-------------|----------|---------------:|---:|---------|
| <img src="img/tak-units/verharp.jpg" width="128" alt="Harpoon Ship" title="VERHARP" /> | `VERHARP` | Harpoon Ship | Veruna | Veruna | 1711 | 5254 | harpoon |
| <img src="img/tak-units/verman.jpg" width="128" alt="Man of War" title="VERMAN" /> | `VERMAN` | Man of War | Veruna | Veruna | 2656 | 7630 | cannon |
| <img src="img/tak-units/verscout.jpg" width="128" alt="Skiff" title="VERSCOUT" /> | `VERSCOUT` | Skiff | Veruna | Veruna | 384 | 2750 | arrow |
| <img src="img/tak-units/vertrans.jpg" width="128" alt="Transport Ship" title="VERTRANS" /> | `VERTRANS` | Transport Ship | Veruna | Veruna | 2333 | 8650 | Arrow |


### VER — Infantry & soldiers

13 units.

| | Code | Name | Description | TEDClass | Cost (mogrium) | HP | Weapons |
|:-:|------|------|-------------|----------|---------------:|---:|---------|
| <img src="img/tak-units/verarch.jpg" width="128" alt="Crossbowman" title="VERARCH" /> | `VERARCH` | Crossbowman | Veruna | Veruna | 300 | 1600 | Bolt |
| <img src="img/tak-units/verat.jpg" width="128" alt="Guard Tower" title="VERAT" /> | `VERAT` | Guard Tower | Veruna | Veruna | 2598 | 4200 | Arrow, Arrow |
| <img src="img/tak-units/verbal.jpg" width="128" alt="Ballista" title="VERBAL" /> | `VERBAL` | Ballista | Veruna | Veruna | 2667 | 3689 | Bolt |
| <img src="img/tak-units/verbers.jpg" width="128" alt="Berserker" title="VERBERS" /> | `VERBERS` | Berserker | Veruna | Veruna | 682 | 2884 | Axe/Sword |
| <img src="img/tak-units/vercen.jpg" width="128" alt="Centaur" title="VERCEN" /> | `VERCEN` | Centaur | Veruna | Veruna | 713 | 3050 | Bow and Arrows |
| <img src="img/tak-units/vercrus.jpg" width="128" alt="Crusader" title="VERCRUS" /> | `VERCRUS` | Crusader | Veruna | Veruna | 1069 | 4325 | Sword |
| <img src="img/tak-units/verfltwr.jpg" width="128" alt="Floating Tower" title="VERFLTWR" /> | `VERFLTWR` | Floating Tower | Veruna | Veruna | 3608 | 9147 | harpoon |
| <img src="img/tak-units/verknigh.jpg" width="128" alt="Amazon Knight" title="VERKNIGH" /> | `VERKNIGH` | Amazon Knight | Veruna | Veruna | 1136 | 2200 | Spear |
| <img src="img/tak-units/vermer.jpg" width="128" alt="Mer Warrior" title="VERMER" /> | `VERMER` | Mer Warrior | Veruna | Veruna | 1103 | 3284 | Trident |
| <img src="img/tak-units/vermort.jpg" width="128" alt="Mortar" title="VERMORT" /> | `VERMORT` | Mortar | Veruna | Veruna | 5546 | 2050 | Mortar |
| <img src="img/tak-units/vermusk.jpg" width="128" alt="Musketeer" title="VERMUSK" /> | `VERMUSK` | Musketeer | Veruna | Veruna | 745 | 1420 | Musket |
| <img src="img/tak-units/verpult.jpg" width="128" alt="Catapult" title="VERPULT" /> | `VERPULT` | Catapult | Veruna | Veruna | 667 | 2289 | Rocky in the Sky |
| <img src="img/tak-units/versword.jpg" width="128" alt="Warrior" title="VERSWORD" /> | `VERSWORD` | Warrior | Veruna | Veruna | 265 | 2617 | Sword |


### VER — Other

3 units.

| | Code | Name | Description | TEDClass | Cost (mogrium) | HP | Weapons |
|:-:|------|------|-------------|----------|---------------:|---:|---------|
| <img src="img/tak-units/verasy.jpg" width="128" alt="Sea Fort" title="VERASY" /> | `VERASY` | Sea Fort | Veruna | Veruna | 2340 | 19064 | — |
| <img src="img/tak-units/vermana.jpg" width="128" alt="Divine Lodestone" title="VERMANA" /> | `VERMANA` | Divine Lodestone | Veruna | Veruna | 7655 | 15092 | — |
| <img src="img/tak-units/verpill.jpg" width="128" alt="Pillar of Light" title="verpill" /> | `verpill` | Pillar of Light | Veruna | Veruna | 3008 | 1800 | — |

---

## ZON — Zhon

**Zhon** — 31 units across 8 categories.


### ZON — Monarch / leader

4 units.

| | Code | Name | Description | TEDClass | Cost (mogrium) | HP | Weapons |
|:-:|------|------|-------------|----------|---------------:|---:|---------|
| <img src="img/tak-units/zonhand.jpg" width="128" alt="Beast Handler" title="ZONHAND" /> | `ZONHAND` | Beast Handler | Zhon | Zhon | 1685 | 1401 | Whip |
| <img src="img/tak-units/zonhunt.jpg" width="128" alt="Thirsha" title="ZONHUNT" /> | `ZONHUNT` | Thirsha | Zhon | Zhon | 10 | 9244 | Lightning, Lightning Ball, Wind Wave |
| — | `ZONHURT` | Injured Thirsha | Zhon | Zhon | 10 | 10000 | Lightning, Lightning Ball, Wind Wave |
| <img src="img/tak-units/zonlord.jpg" width="128" alt="Beast Lord" title="ZONLORD" /> | `ZONLORD` | Beast Lord | Zhon | Zhon | 5887 | 4300 | bolo |


### ZON — Builder units

2 units.

| | Code | Name | Description | TEDClass | Cost (mogrium) | HP | Weapons |
|:-:|------|------|-------------|----------|---------------:|---:|---------|
| <img src="img/tak-units/zonsham.jpg" width="128" alt="Shaman" title="ZONSHAM" /> | `ZONSHAM` | Shaman | Zhon | Zhon | 6899 | 2341 | lightning |
| <img src="img/tak-units/zontrain.jpg" width="128" alt="Beast Tamer" title="ZONTRAIN" /> | `ZONTRAIN` | Beast Tamer | Zhon | Zhon | 3540 | 1751 | — |


### ZON — Buildings & fortifications

1 unit.

| | Code | Name | Description | TEDClass | Cost (mogrium) | HP | Weapons |
|:-:|------|------|-------------|----------|---------------:|---:|---------|
| <img src="img/tak-units/zonlode.jpg" width="128" alt="Lodestone" title="zonlode" /> | `zonlode` | Lodestone | Zhon | Zhon | 492 | 15680 | — |


### ZON — Magic users (mages, priests, necromancers)

6 units.

| | Code | Name | Description | TEDClass | Cost (mogrium) | HP | Weapons |
|:-:|------|------|-------------|----------|---------------:|---:|---------|
| <img src="img/tak-units/zonbasil.jpg" width="128" alt="Basilisk" title="ZONBASIL" /> | `ZONBASIL` | Basilisk | Zhon | Zhon | 1784 | 900 | Individual Turn To Stone |
| <img src="img/tak-units/zondrag.jpg" width="128" alt="Ancient Dragon" title="ZONDRAG" /> | `ZONDRAG` | Ancient Dragon | Zhon | Zhon | 47114 | 23759 | Fire Breath, Lightning Ball, Shockring |
| <img src="img/tak-units/zondrake.jpg" width="128" alt="Drake" title="ZONDRAKE" /> | `ZONDRAKE` | Drake | Zhon | Zhon | 3004 | 2786 | Fire Breath |
| <img src="img/tak-units/zonflies.jpg" width="128" alt="Wisp" title="ZONFLIES" /> | `ZONFLIES` | Wisp | Zhon | Zhon | 1300 | 1375 | lightning |
| <img src="img/tak-units/zongod.jpg" width="128" alt="Wrath of Tammuz" title="ZONGOD" /> | `ZONGOD` | Wrath of Tammuz | Zhon | Zhon | 100000 | 23500 | Hurricane |
| <img src="img/tak-units/zonharp.jpg" width="128" alt="Harpy" title="ZONHARP" /> | `ZONHARP` | Harpy | Zhon | Zhon | 2562 | 913 | Individual Mind Control |


### ZON — Flying units

3 units.

| | Code | Name | Description | TEDClass | Cost (mogrium) | HP | Weapons |
|:-:|------|------|-------------|----------|---------------:|---:|---------|
| <img src="img/tak-units/zonbat.jpg" width="128" alt="Bat" title="ZONBAT" /> | `ZONBAT` | Bat | Zhon | Zhon | 292 | 142 | — |
| <img src="img/tak-units/zongryp.jpg" width="128" alt="Gryphon" title="ZONGRYP" /> | `ZONGRYP` | Gryphon | Zhon | Zhon | 859 | 1911 | Throwing spear |
| <img src="img/tak-units/zonroc.jpg" width="128" alt="Roc" title="ZONROC" /> | `ZONROC` | Roc | Zhon | Zhon | 819 | 2100 | — |


### ZON — Naval units

2 units.

| | Code | Name | Description | TEDClass | Cost (mogrium) | HP | Weapons |
|:-:|------|------|-------------|----------|---------------:|---:|---------|
| <img src="img/tak-units/zonbar.jpg" width="128" alt="Giant Barracuda" title="ZONBAR" /> | `ZONBAR` | Giant Barracuda | Zhon | Zhon | 5768 | 11101 | Teeth |
| <img src="img/tak-units/zonkrak.jpg" width="128" alt="Kraken" title="ZONKRAK" /> | `ZONKRAK` | Kraken | Zhon | Zhon | 768 | 4101 | Water Ball |


### ZON — Infantry & soldiers

11 units.

| | Code | Name | Description | TEDClass | Cost (mogrium) | HP | Weapons |
|:-:|------|------|-------------|----------|---------------:|---:|---------|
| <img src="img/tak-units/zonamoe.jpg" width="128" alt="Giant Orm" title="ZONAMOE" /> | `ZONAMOE` | Giant Orm | Zhon | Zhon | 1784 | 5900 | Bite |
| <img src="img/tak-units/zongiant.jpg" width="128" alt="Stone Giant" title="ZONGIANT" /> | `ZONGIANT` | Stone Giant | Zhon | Zhon | 2951 | 10310 | Flying Stones |
| <img src="img/tak-units/zonglyph.jpg" width="128" alt="Death Totem" title="ZONGLYPH" /> | `ZONGLYPH` | Death Totem | Zhon | Zhon | 5582 | 13432 | lightning |
| <img src="img/tak-units/zongob.jpg" width="128" alt="Goblin" title="ZONGOB" /> | `ZONGOB` | Goblin | Zhon | Zhon | 173 | 1211 | Dead Guy Bone |
| <img src="img/tak-units/zonorc.jpg" width="128" alt="Jungle Orc" title="ZONORC" /> | `ZONORC` | Jungle Orc | Zhon | Zhon | 1397 | 4612 | South Paw Sally |
| <img src="img/tak-units/zonswamp.jpg" width="128" alt="Swamp Beast" title="ZONSWAMP" /> | `ZONSWAMP` | Swamp Beast | Zhon | Zhon | 1412 | 3638 | Claws |
| <img src="img/tak-units/zontroll.jpg" width="128" alt="Troll" title="ZONTROLL" /> | `ZONTROLL` | Troll | Zhon | Zhon | 354 | 3514 | Axe Thingy |
| <img src="img/tak-units/zonwolf.jpg" width="128" alt="Spirit Wolf" title="ZONWOLF" /> | `ZONWOLF` | Spirit Wolf | Zhon | Zhon | 1685 | 3471 | Blade |
| — | `ZONWOLF2` | Risen Wolf | Zhon | Zhon | 977 | 1407 | Bite |
| — | `zonspide` | Trapdoor Spider | Zhon | Zhon | 6682 | 15808 | Claws |
| <img src="img/tak-units/zonter.jpg" width="128" alt="Hunter" title="zonter" /> | `zonter` | Hunter | Zhon | Zhon | 311 | 1254 | spear |


### ZON — Other

2 units.

| | Code | Name | Description | TEDClass | Cost (mogrium) | HP | Weapons |
|:-:|------|------|-------------|----------|---------------:|---:|---------|
| <img src="img/tak-units/zonmana.jpg" width="128" alt="Divine Lodestone" title="ZONMANA" /> | `ZONMANA` | Divine Lodestone | Zhon | Zhon | 6556 | 15092 | — |
| <img src="img/tak-units/zonfire.jpg" width="128" alt="Sacred Fire" title="zonfire" /> | `zonfire` | Sacred Fire | Zhon | Zhon | 214 | 845 | — |

---

## CRE — Creon

**Creon** — 25 units across 8 categories.


### CRE — Monarch / leader

1 unit.

| | Code | Name | Description | TEDClass | Cost (mogrium) | HP | Weapons |
|:-:|------|------|-------------|----------|---------------:|---:|---------|
| <img src="img/tak-units/cresage.jpg" width="128" alt="Sage" title="CRESAGE" /> | `CRESAGE` | Sage | Creon | Creon | 100000 | 15750 | Blue Flame, Mortar, Energy Blast |


### CRE — Builder units

2 units.

| | Code | Name | Description | TEDClass | Cost (mogrium) | HP | Weapons |
|:-:|------|------|-------------|----------|---------------:|---:|---------|
| <img src="img/tak-units/crechie.jpg" width="128" alt="Chief Engineer" title="CRECHIE" /> | `CRECHIE` | Chief Engineer | Creon | Creon | 4734 | 1870 | Taser, Freeze Blast, Long Term Stun |
| <img src="img/tak-units/cremech.jpg" width="128" alt="Mechanic" title="CREMECH" /> | `CREMECH` | Mechanic | Creon | Creon | 355 | 1203 | Taser, Freeze Beam |


### CRE — Buildings & fortifications

3 units.

| | Code | Name | Description | TEDClass | Cost (mogrium) | HP | Weapons |
|:-:|------|------|-------------|----------|---------------:|---:|---------|
| <img src="img/tak-units/cregate.jpg" width="128" alt="Gate" title="CREGATE" /> | `CREGATE` | Gate | Creon | Creon | 503 | 18531 | — |
| <img src="img/tak-units/crelode.jpg" width="128" alt="Mana Refinery" title="CRELODE" /> | `CRELODE` | Mana Refinery | Creon | Creon | 280 | 5680 | — |
| <img src="img/tak-units/crewall.jpg" width="128" alt="Wall" title="CREWALL" /> | `CREWALL` | Wall | Creon | Creon | 74 | 4000 | — |


### CRE — Magic users (mages, priests, necromancers)

1 unit.

| | Code | Name | Description | TEDClass | Cost (mogrium) | HP | Weapons |
|:-:|------|------|-------------|----------|---------------:|---:|---------|
| <img src="img/tak-units/cregod.jpg" width="128" alt="Ghost of Garacaius" title="CREGOD" /> | `CREGOD` | Ghost of Garacaius | Creon | Creon | 360000 | 29999 | Supernatural Staff, Earthquakes, Ice Storms |


### CRE — Flying units

3 units.

| | Code | Name | Description | TEDClass | Cost (mogrium) | HP | Weapons |
|:-:|------|------|-------------|----------|---------------:|---:|---------|
| <img src="img/tak-units/creaeri.jpg" width="128" alt="Aerial Juggernaut" title="CREAERI" /> | `CREAERI` | Aerial Juggernaut | Creon | Creon | 42161 | 29810 | anti-air arrows, cannon, cannon |
| <img src="img/tak-units/crebarn.jpg" width="128" alt="Barnstormer" title="CREBARN" /> | `CREBARN` | Barnstormer | Creon | Creon | 213 | 148 | — |
| <img src="img/tak-units/credrag.jpg" width="128" alt="Neo Dragon" title="CREDRAG" /> | `CREDRAG` | Neo Dragon | Creon | Creon | 5652 | 5135 | Blue Flame, Freezing Breath, Freezing Storm |


### CRE — Naval units

4 units.

| | Code | Name | Description | TEDClass | Cost (mogrium) | HP | Weapons |
|:-:|------|------|-------------|----------|---------------:|---:|---------|
| <img src="img/tak-units/creiron.jpg" width="128" alt="Iron Clad" title="CREIRON" /> | `CREIRON` | Iron Clad | Creon | Creon | 3645 | 12864 | cannon, cannon |
| <img src="img/tak-units/crenavy.jpg" width="128" alt="Navy Yard" title="CRENAVY" /> | `CRENAVY` | Navy Yard | Creon | Creon | 1872 | 15158 | — |
| <img src="img/tak-units/crester.jpg" width="128" alt="Stern Wheeler" title="CRESTER" /> | `CRESTER` | Stern Wheeler | Creon | Creon | 3419 | 8105 | Cannon |
| <img src="img/tak-units/cresubm.jpg" width="128" alt="Submersible" title="CRESUBM" /> | `CRESUBM` | Submersible | Creon | Creon | 2156 | 3674 | Marine Mortar |


### CRE — Infantry & soldiers

8 units.

| | Code | Name | Description | TEDClass | Cost (mogrium) | HP | Weapons |
|:-:|------|------|-------------|----------|---------------:|---:|---------|
| <img src="img/tak-units/creauto.jpg" width="128" alt="Automaton" title="CREAUTO" /> | `CREAUTO` | Automaton | Creon | Creon | 301 | 2905 | Sword |
| <img src="img/tak-units/crebeas.jpg" width="128" alt="Beast Rider" title="CREBEAS" /> | `CREBEAS` | Beast Rider | Creon | Creon | 1820 | 5300 | Cannon, Beast Claws |
| <img src="img/tak-units/crebomb.jpg" width="128" alt="Bomb Sprinkler" title="CREBOMB" /> | `CREBOMB` | Bomb Sprinkler | Creon | Creon | 6607 | 11650 | Cannonball |
| <img src="img/tak-units/crefire.jpg" width="128" alt="Fire Wagon" title="CREFIRE" /> | `CREFIRE` | Fire Wagon | Creon | Creon | 778 | 2785 | Real fire |
| <img src="img/tak-units/cregatl.jpg" width="128" alt="Gatling Crossbow" title="CREGATL" /> | `CREGATL` | Gatling Crossbow | Creon | Creon | 3506 | 6605 | Arrow |
| <img src="img/tak-units/crepris.jpg" width="128" alt="Prismatic Mirror" title="CREPRIS" /> | `CREPRIS` | Prismatic Mirror | Creon | Creon | 8565 | 2830 | Lightbeam |
| <img src="img/tak-units/creshoc.jpg" width="128" alt="Shock Trooper" title="CRESHOC" /> | `CRESHOC` | Shock Trooper | Creon | Creon | 982 | 2325 | Taser |
| <img src="img/tak-units/cretort.jpg" width="128" alt="Tortoise" title="CRETORT" /> | `CRETORT` | Tortoise | Creon | Creon | 780 | 3203 | Cannonball |


### CRE — Other

3 units.

| | Code | Name | Description | TEDClass | Cost (mogrium) | HP | Weapons |
|:-:|------|------|-------------|----------|---------------:|---:|---------|
| <img src="img/tak-units/creacad.jpg" width="128" alt="Academy" title="CREACAD" /> | `CREACAD` | Academy | Creon | Creon | 9363 | 26104 | — |
| <img src="img/tak-units/cremana.jpg" width="128" alt="Mana Amplifier" title="CREMANA" /> | `CREMANA` | Mana Amplifier | Creon | Creon | 9352 | 13892 | — |
| <img src="img/tak-units/cresmit.jpg" width="128" alt="Smithy" title="CRESMIT" /> | `CRESMIT` | Smithy | Creon | Creon | 1564 | 13946 | — |

---

## MON — Monsters

**Monsters** — 6 units across 2 categories.


### MON — Naval units

1 unit.

| | Code | Name | Description | TEDClass | Cost (mogrium) | HP | Weapons |
|:-:|------|------|-------------|----------|---------------:|---:|---------|
| — | `Monpiran` | Piranha | MON | Monster | 10 | 100 | Teeth |


### MON — Infantry & soldiers

5 units.

| | Code | Name | Description | TEDClass | Cost (mogrium) | HP | Weapons |
|:-:|------|------|-------------|----------|---------------:|---:|---------|
| — | `MONBOAR` | Giant Boar | Monster | Monster | 10 | 300 | Tusks |
| — | `MONDEV` | Devourer | Monster | Monster | 10 | 10000 | Arms |
| — | `MONELEM` | Sea Serpent | Monster | Monster | 3451 | 16031 | Water Ball |
| — | `MONGHOUL` | Ghoul | Monster | Monster | 10 | 3000 | Claws |
| — | `MONMUM` | Mummy | undead | Monster | 10 | 4700 | Fist |

---

## LIF — Wildlife

**Wildlife** — 6 units across 2 categories.


### LIF — Infantry & soldiers

2 units.

| | Code | Name | Description | TEDClass | Cost (mogrium) | HP | Weapons |
|:-:|------|------|-------------|----------|---------------:|---:|---------|
| — | `LIFSABER` | Saber Tooth Tiger | Animal | Animal | 10 | 569 | Claws |
| — | `LIFWOLF` | Wolf | Animal | Animal | 10 | 800 | Claws |


### LIF — Other

4 units.

| | Code | Name | Description | TEDClass | Cost (mogrium) | HP | Weapons |
|:-:|------|------|-------------|----------|---------------:|---:|---------|
| — | `LIFBIRD` | Bird | Animal | Animal | 100 | 100 | — |
| — | `LIFCOW` | Cow | Animal | Animal | 100 | 100 | — |
| — | `LIFDEER` | Deer | Animal | Animal | 10 | 100 | — |
| — | `LIFDEER2` | Buck | Animal | Animal | 10 | 100 | — |

---

## NPC — NPCs

**NPCs** — 28 units across 3 categories.


### NPC — Naval units

1 unit.

| | Code | Name | Description | TEDClass | Cost (mogrium) | HP | Weapons |
|:-:|------|------|-------------|----------|---------------:|---:|---------|
| <img src="img/tak-units/npcrixx.jpg" width="128" alt="Solan Rixx Flagship" title="NPCRIXX" /> | `NPCRIXX` | Solan Rixx Flagship | Mission | Mission | 10 | 8888 | Bow and Arrows |


### NPC — Infantry & soldiers

12 units.

| | Code | Name | Description | TEDClass | Cost (mogrium) | HP | Weapons |
|:-:|------|------|-------------|----------|---------------:|---:|---------|
| — | `NPCBEG2` | Beggar | NPC | NPC | 10 | 600 | Sword |
| <img src="img/tak-units/npcdern.jpg" width="128" alt="Lordling Dernhest" title="NPCDERN" /> | `NPCDERN` | Lordling Dernhest | Mission | Mission | 10 | 2200 | Staff |
| <img src="img/tak-units/npcemen.jpg" width="128" alt="Emen the Messenger" title="NPCEMEN" /> | `NPCEMEN` | Emen the Messenger | Mission | Mission | 10 | 1840 | Dagger |
| — | `NPCFARM2` | Farmer | NPC | NPC | 10 | 1000 | Sword |
| <img src="img/tak-units/npcheket.jpg" width="128" alt="Mirazi Heket" title="NPCHEKET" /> | `NPCHEKET` | Mirazi Heket | Mission | Mission | 10 | 4500 | Dagger |
| — | `NPCHUNT` | Nyrian Hunter | NPC | NPC | 10 | 1952 | Hoe |
| <img src="img/tak-units/npcjor.jpg" width="128" alt="Joreth of Heldain" title="NPCJOR" /> | `NPCJOR` | Joreth of Heldain | Mission | Mission | 10 | 2340 | Sword |
| <img src="img/tak-units/npcjor2.jpg" width="128" alt="Joreth" title="NPCJOR2" /> | `NPCJOR2` | Joreth | Mission | Mission | 10 | 3840 | Sword |
| <img src="img/tak-units/npcleim.jpg" width="128" alt="Baron Leimar" title="NPCLEIM" /> | `NPCLEIM` | Baron Leimar | NPC | NPC | 10 | 3654 | Sword |
| — | `NPCPEAS2` | Peasant | NPC | NPC | 10 | 650 | Sword |
| — | `NPCPOW2` | Prisoner I | NPC | NPC | 1069 | 3455 | Chains |
| — | `NPCTRIBE` | Zhonian Tribesman | NPC | NPC | 10 | 1500 | Axe |


### NPC — Other

15 units.

| | Code | Name | Description | TEDClass | Cost (mogrium) | HP | Weapons |
|:-:|------|------|-------------|----------|---------------:|---:|---------|
| — | `NPCALCH` | Alchemist | Mission | Mission | 10 | 1140 | — |
| — | `NPCBEG` | Vagrant | NPC | NPC | 10 | 600 | — |
| <img src="img/tak-units/npcburi.jpg" width="128" alt="Lord Buriash" title="NPCBURI" /> | `NPCBURI` | Lord Buriash | Mission | Mission | 10 | 2940 | — |
| <img src="img/tak-units/npcduma.jpg" width="128" alt="Duma Goh" title="NPCDUMA" /> | `NPCDUMA` | Duma Goh | Mission | Mission | 10 | 1840 | — |
| — | `NPCFARM` | Field Hand | NPC | NPC | 10 | 1000 | — |
| — | `NPCFLAG` | Flag | Mission | Mission | 10 | 29999 | — |
| — | `NPCPEAS` | Serf | NPC | NPC | 10 | 650 | — |
| — | `NPCPOW1` | Prisoner | NPC | NPC | 10 | 570 | — |
| — | `NPCREF` | Refugee | NPC | NPC | 10 | 500 | — |
| — | `NPCSAIL` | Sailor | NPC | NPC | 10 | 1000 | Gibberish |
| — | `NPCSHOP` | Shopkeeper | NPC | NPC | 10 | 700 | — |
| <img src="img/tak-units/npctemp.jpg" width="128" alt="Temple of Belial" title="NPCTEMP" /> | `NPCTEMP` | Temple of Belial | NPC | npc | 7560 | 28134 | — |
| — | `NPCTEMP2` | Temple of Anu | NPC | npc | 10 | 28146 | — |
| <img src="img/tak-units/npcthesh.jpg" width="128" alt="Heart of Thesh" title="NPCTHESH" /> | `NPCTHESH` | Heart of Thesh | NPC | npc | 10 | 28134 | — |
| <img src="img/tak-units/npcwagon.jpg" width="128" alt="Bottle Wagon" title="NPCWAGON" /> | `NPCWAGON` | Bottle Wagon | Mission | Mission | 10 | 5640 | — |

---

