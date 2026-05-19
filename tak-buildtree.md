# Reference — TA: Kingdoms Build Tree

How units get into the game in *TA: Kingdoms*: each builder
(monarch, castle, keep, trainer) has a directory under
`canbuild/<builder>/`, and every file in that directory is a TDF
specifying a buildable unit with a `[Menu] { Priority = N; }` block.
We sort by `Priority` to produce the list each builder shows in
order.

- **32 builders** across 5 side(s).
- **196 `(builder, unit)` pairs total.**

Unlike TA, TA:K's build menu is **linear**, not a 2×3 grid — so each
builder block below is a single ordered table. The `Priority` column
is the value of `[Menu].Priority` from `canbuild/<builder>/<unit>.tdf`
(lower = appears first in the in-game menu).

Column reference:

- **Code** — the buildable unit's `unitname=` (the FBI lookup key).
- **Name** — the FBI's `name=` field (player-visible display name).
- **Description** — the FBI's `description=` field, frequently just
  the side name in TA:K (`Aramon`, `Taros`, …).

For field semantics, see the kbot docs:
- [FBI / TDF / OTA](https://github.com/coreprime/kbot/blob/main/docs/formats/tdf.md)
  — what each FBI field controls.
- [TA vs TA:K formats matrix](https://github.com/coreprime/kbot/blob/main/docs/formats/compare.md)
  — how TA:K's `canbuild/` directory model differs from TA's
  `gamedata/sidedata.tdf` + `download/*.tdf` model.

Full per-unit stats live in [TA:K unit IDs](tak-units.md).

> [!TIP]
> **To regenerate this page**, run `kbot document --game takingdoms`
> (or `task document-tak`).

## Contents

- [Aramon](#ara)
  - [Monarch](#aramon---monarch)
  - [Castle & keep](#aramon---castle--keep)
  - [Builders](#aramon---builders)
  - [Spellcaster trainers](#aramon---spellcaster-trainers)
  - [Aerial trainers](#aramon---aerial-trainers)
- [Taros](#tar)
  - [Castle & keep](#taros---castle--keep)
  - [Spellcaster trainers](#taros---spellcaster-trainers)
  - [Other trainers](#taros---other-trainers)
- [Veruna](#ver)
  - [Monarch](#veruna---monarch)
  - [Castle & keep](#veruna---castle--keep)
  - [Spellcaster trainers](#veruna---spellcaster-trainers)
  - [Other trainers](#veruna---other-trainers)
- [Zhon](#zon)
  - [Monarch](#zhon---monarch)
  - [Spellcaster trainers](#zhon---spellcaster-trainers)
  - [Other trainers](#zhon---other-trainers)
- [Creon](#cre)
  - [Other trainers](#creon---other-trainers)

---

## ARA — Aramon

6 builders across 5 tiers.


### Aramon — Monarch

#### `ARAKING` — Elsin

_Aramon_

<table>
<tr>
<td valign="top" width="160"><img src="img/tak-units/araking.jpg" width="128" alt="Elsin" title="ARAKING" /><br/><sub><code>ARAKING</code></sub></td>
<td>

| | Priority | Code | Name | Description |
|:-:|---------:|------|------|-------------|
| <img src="img/tak-units/arawall.jpg" width="96" alt="Wall" title="ARAWALL" /> | 1 | `ARAWALL` | Wall | Aramon |
| <img src="img/tak-units/arangate.jpg" width="96" alt="Gate" title="ARANGATE" /> | 2 | `ARANGATE` | Gate | Aramon |
| <img src="img/tak-units/aralode.jpg" width="96" alt="Lodestone" title="ARALODE" /> | 3 | `ARALODE` | Lodestone | Aramon |
| <img src="img/tak-units/araat.jpg" width="96" alt="Watch Tower" title="ARAAT" /> | 4 | `ARAAT` | Watch Tower | Aramon |
| <img src="img/tak-units/aratrans.jpg" width="96" alt="Ark" title="ARATRANS" /> | 5 | `ARATRANS` | Ark | Aramon |
| <img src="img/tak-units/aragod.jpg" width="96" alt="Avatar of Anu" title="ARAGOD" /> | 10 | `ARAGOD` | Avatar of Anu | Aramon |


<sub><b>7</b> buildable units.</sub>
</td>
</tr>
</table>



### Aramon — Castle & keep

#### `ARACASTL` — Keep

_Aramon_

<table>
<tr>
<td valign="top" width="160"><img src="img/tak-units/aracastl.jpg" width="128" alt="Keep" title="ARACASTL" /><br/><sub><code>ARACASTL</code></sub></td>
<td>

| | Priority | Code | Name | Description |
|:-:|---------:|------|------|-------------|
| <img src="img/tak-units/arabroad.jpg" width="96" alt="Barbarian" title="ARABROAD" /> | 1 | `ARABROAD` | Barbarian | Aramon |
| <img src="img/tak-units/arabow.jpg" width="96" alt="Mage Archer" title="ARABOW" /> | 2 | `ARABOW` | Mage Archer | Aramon |
| <img src="img/tak-units/arapal.jpg" width="96" alt="Knight" title="ARAPAL" /> | 3 | `ARAPAL` | Knight | Aramon |
| <img src="img/tak-units/arasmith.jpg" width="96" alt="Titan" title="ARASMITH" /> | 4 | `ARASMITH` | Titan | Aramon |
| <img src="img/tak-units/aracan.jpg" width="96" alt="Cannoneer" title="ARACAN" /> | 5 | `ARACAN` | Cannoneer | Aramon |
| <img src="img/tak-units/araspy.jpg" width="96" alt="Assassin" title="ARASPY" /> | 6 | `ARASPY` | Assassin | Aramon |
| <img src="img/tak-units/arasiege.jpg" width="96" alt="Rolling Tower" title="ARASIEGE" /> | 7 | `ARASIEGE` | Rolling Tower | Aramon |
| <img src="img/tak-units/arapries.jpg" width="96" alt="Acolyte" title="ARAPRIES" /> | 8 | `ARAPRIES` | Acolyte | Aramon |


<sub><b>9</b> buildable units.</sub>
</td>
</tr>
</table>


#### `ARAKEEP` — Barracks

_Aramon_

<table>
<tr>
<td valign="top" width="160"><img src="img/tak-units/arakeep.jpg" width="128" alt="Barracks" title="ARAKEEP" /><br/><sub><code>ARAKEEP</code></sub></td>
<td>

| | Priority | Code | Name | Description |
|:-:|---------:|------|------|-------------|
| <img src="img/tak-units/arafast.jpg" width="96" alt="Spyhawk" title="arafast" /> | 1 | `ARAFAST` | Spyhawk | Aramon |
| <img src="img/tak-units/arasword.jpg" width="96" alt="Swordsman" title="ARASWORD" /> | 2 | `ARASWORD` | Swordsman | Aramon |
| <img src="img/tak-units/araarch.jpg" width="96" alt="Archer" title="ARAARCH" /> | 3 | `ARAARCH` | Archer | Aramon |
| <img src="img/tak-units/araknigh.jpg" width="96" alt="Horseman" title="ARAKNIGH" /> | 4 | `ARAKNIGH` | Horseman | Aramon |
| <img src="img/tak-units/arapult.jpg" width="96" alt="Catapult" title="ARAPULT" /> | 5 | `ARAPULT` | Catapult | Aramon |
| <img src="img/tak-units/arabuild.jpg" width="96" alt="Mage Builder" title="ARABUILD" /> | 6 | `ARABUILD` | Mage Builder | Aramon |


<sub><b>6</b> buildable units.</sub>
</td>
</tr>
</table>



### Aramon — Builders

#### `ARABUILD` — Mage Builder

_Aramon_

<table>
<tr>
<td valign="top" width="160"><img src="img/tak-units/arabuild.jpg" width="128" alt="Mage Builder" title="ARABUILD" /><br/><sub><code>ARABUILD</code></sub></td>
<td>

| | Priority | Code | Name | Description |
|:-:|---------:|------|------|-------------|
| <img src="img/tak-units/arawall.jpg" width="96" alt="Wall" title="ARAWALL" /> | 1 | `ARAWALL` | Wall | Aramon |
| <img src="img/tak-units/aralode.jpg" width="96" alt="Lodestone" title="ARALODE" /> | 2 | `ARALODE` | Lodestone | Aramon |
| <img src="img/tak-units/arawar.jpg" width="96" alt="War Galley" title="ARAWAR" /> | 3 | `ARAWAR` | War Galley | Aramon |
| <img src="img/tak-units/araat.jpg" width="96" alt="Watch Tower" title="ARAAT" /> | 4 | `ARAAT` | Watch Tower | Aramon |
| <img src="img/tak-units/arassh.jpg" width="96" alt="Stronghold" title="ARASSH" /> | 5 | `ARASSH` | Stronghold | Aramon |
| <img src="img/tak-units/aratre.jpg" width="96" alt="Trebuchet" title="ARATRE" /> | 6 | `ARATRE` | Trebuchet | Aramon |
| <img src="img/tak-units/arakeep.jpg" width="96" alt="Barracks" title="ARAKEEP" /> | 7 | `ARAKEEP` | Barracks | Aramon |
| <img src="img/tak-units/aracastl.jpg" width="96" alt="Keep" title="ARACASTL" /> | 8 | `ARACASTL` | Keep | Aramon |


<sub><b>8</b> buildable units.</sub>
</td>
</tr>
</table>



### Aramon — Spellcaster trainers

#### `ARAPRIES` — Acolyte

_Aramon_

<table>
<tr>
<td valign="top" width="160"><img src="img/tak-units/arapries.jpg" width="128" alt="Acolyte" title="ARAPRIES" /><br/><sub><code>ARAPRIES</code></sub></td>
<td>

| | Priority | Code | Name | Description |
|:-:|---------:|------|------|-------------|
| <img src="img/tak-units/aragren.jpg" width="96" alt="Grenadier" title="ARAGREN" /> | 0 | `ARAGREN` | Grenadier | Aramon |
| <img src="img/tak-units/aramana.jpg" width="96" alt="Divine Lodestone" title="ARAMANA" /> | 1 | `ARAMANA` | Divine Lodestone | Aramon |
| <img src="img/tak-units/aradrag.jpg" width="96" alt="Gold Dragon" title="ARADRAG" /> | 2 | `ARADRAG` | Gold Dragon | Aramon |
| <img src="img/tak-units/arafly.jpg" width="96" alt="Flying Builder" title="arafly" /> | 4 | `ARAFLY` | Flying Builder | Aramon |


<sub><b>4</b> buildable units.</sub>
</td>
</tr>
</table>



### Aramon — Aerial trainers

#### `ARAFLY` — Flying Builder

_Aramon_

<table>
<tr>
<td valign="top" width="160"><img src="img/tak-units/arafly.jpg" width="128" alt="Flying Builder" title="arafly" /><br/><sub><code>ARAFLY</code></sub></td>
<td>

| | Priority | Code | Name | Description |
|:-:|---------:|------|------|-------------|
| <img src="img/tak-units/arawall.jpg" width="96" alt="Wall" title="ARAWALL" /> | 1 | `ARAWALL` | Wall | Aramon |
| <img src="img/tak-units/aratre.jpg" width="96" alt="Trebuchet" title="ARATRE" /> | 2 | `ARATRE` | Trebuchet | Aramon |
| <img src="img/tak-units/aralode.jpg" width="96" alt="Lodestone" title="ARALODE" /> | 3 | `ARALODE` | Lodestone | Aramon |
| <img src="img/tak-units/araat.jpg" width="96" alt="Watch Tower" title="ARAAT" /> | 4 | `ARAAT` | Watch Tower | Aramon |
| <img src="img/tak-units/arawar.jpg" width="96" alt="War Galley" title="ARAWAR" /> | 5 | `ARAWAR` | War Galley | Aramon |
| <img src="img/tak-units/arassh.jpg" width="96" alt="Stronghold" title="ARASSH" /> | 6 | `ARASSH` | Stronghold | Aramon |
| <img src="img/tak-units/arakeep.jpg" width="96" alt="Barracks" title="ARAKEEP" /> | 7 | `ARAKEEP` | Barracks | Aramon |
| <img src="img/tak-units/aracastl.jpg" width="96" alt="Keep" title="ARACASTL" /> | 8 | `ARACASTL` | Keep | Aramon |


<sub><b>8</b> buildable units.</sub>
</td>
</tr>
</table>


---

## TAR — Taros

7 builders across 3 tiers.


### Taros — Castle & keep

#### `TARCASTL` — Cabal

_Taros_

<table>
<tr>
<td valign="top" width="160"><img src="img/tak-units/tarcastl.jpg" width="128" alt="Cabal" title="TARCASTL" /><br/><sub><code>TARCASTL</code></sub></td>
<td>

| | Priority | Code | Name | Description |
|:-:|---------:|------|------|-------------|
| <img src="img/tak-units/tarzom.jpg" width="96" alt="Zombie" title="TARZOM" /> | 1 | `TARZOM` | Zombie | Taros |
| <img src="img/tak-units/targarg.jpg" width="96" alt="Gargoyle" title="TARGARG" /> | 2 | `TARGARG` | Gargoyle | Taros |
| <img src="img/tak-units/tartroop.jpg" width="96" alt="Executioner" title="TARTROOP" /> | 3 | `TARTROOP` | Executioner | Taros |
| <img src="img/tak-units/tarblack.jpg" width="96" alt="Black Knight" title="TARBLACK" /> | 4 | `TARBLACK` | Black Knight | Taros |
| <img src="img/tak-units/tarship.jpg" width="96" alt="Ghost Ship" title="TARSHIP" /> | 5 | `TARSHIP` | Ghost Ship | Taros |
| <img src="img/tak-units/tartb.jpg" width="96" alt="Dark Mason" title="TARTB" /> | 6 | `TARTB` | Dark Mason | Taros |


<sub><b>6</b> buildable units.</sub>
</td>
</tr>
</table>



### Taros — Spellcaster trainers

#### `TARNECRO` — Lokken

_Taros_

<table>
<tr>
<td valign="top" width="160"><img src="img/tak-units/tarnecro.jpg" width="128" alt="Lokken" title="TARNECRO" /><br/><sub><code>TARNECRO</code></sub></td>
<td>

| | Priority | Code | Name | Description |
|:-:|---------:|------|------|-------------|
| <img src="img/tak-units/tarwall.jpg" width="96" alt="Wall" title="TARWALL" /> | 1 | `TARWALL` | Wall | Taros |
| <img src="img/tak-units/tarlode.jpg" width="96" alt="Lodestone" title="tarlode" /> | 2 | `TARLODE` | Lodestone | Taros |
| <img src="img/tak-units/tarngate.jpg" width="96" alt="Gate" title="TARNGATE" /> | 3 | `TARNGATE` | Gate | Taros |
| <img src="img/tak-units/tarcage.jpg" width="96" alt="Caged Demon" title="TARCAGE" /> | 4 | `TARCAGE` | Caged Demon | Taros |
| <img src="img/tak-units/tarcastl.jpg" width="96" alt="Cabal" title="TARCASTL" /> | 5 | `TARCASTL` | Cabal | Taros |
| <img src="img/tak-units/tardung.jpg" width="96" alt="Abyss" title="TARDUNG" /> | 6 | `TARDUNG` | Abyss | Taros |
| <img src="img/tak-units/tarhell.jpg" width="96" alt="Temple" title="TARHELL" /> | 7 | `TARHELL` | Temple | Taros |
| <img src="img/tak-units/targod.jpg" width="96" alt="Spawn of Belial" title="TARGOD" /> | 10 | `TARGOD` | Spawn of Belial | Taros |


<sub><b>8</b> buildable units.</sub>
</td>
</tr>
</table>


#### `TARPRIE2` — Darkest Priest

_Taros_

<table>
<tr>
<td valign="top" width="160"><img src="img/tak-units/tarprie2.jpg" width="128" alt="Darkest Priest" title="TARPRIE2" /><br/><sub><code>TARPRIE2</code></sub></td>
<td>

| | Priority | Code | Name | Description |
|:-:|---------:|------|------|-------------|
| <img src="img/tak-units/npctemp.jpg" width="96" alt="Temple of Belial" title="NPCTEMP" /> | 1 | `NPCTEMP` | Temple of Belial | NPC |


<sub><b>1</b> buildable unit.</sub>
</td>
</tr>
</table>


#### `TARPRIES` — Dark Priest

_Taros_

<table>
<tr>
<td valign="top" width="160"><img src="img/tak-units/tarpries.jpg" width="128" alt="Dark Priest" title="TARPRIES" /><br/><sub><code>TARPRIES</code></sub></td>
<td>

| | Priority | Code | Name | Description |
|:-:|---------:|------|------|-------------|
| <img src="img/tak-units/tarmana.jpg" width="96" alt="Divine Lodestone" title="TARMANA" /> | 1 | `TARMANA` | Divine Lodestone | Taros |
| <img src="img/tak-units/tardrag.jpg" width="96" alt="Black Dragon" title="TARDRAG" /> | 2 | `TARDRAG` | Black Dragon | Taros |


<sub><b>3</b> buildable units.</sub>
</td>
</tr>
</table>



### Taros — Other trainers

#### `TARDUNG` — Abyss

_Taros_

<table>
<tr>
<td valign="top" width="160"><img src="img/tak-units/tardung.jpg" width="128" alt="Abyss" title="TARDUNG" /><br/><sub><code>TARDUNG</code></sub></td>
<td>

| | Priority | Code | Name | Description |
|:-:|---------:|------|------|-------------|
| <img src="img/tak-units/tararch.jpg" width="96" alt="Skeleton Archer" title="TARARCH" /> | 1 | `TARARCH` | Skeleton Archer | Taros |
| <img src="img/tak-units/tarbeak.jpg" width="96" alt="Iron Beak" title="TARBEAK" /> | 2 | `TARBEAK` | Iron Beak | Taros |
| <img src="img/tak-units/tarfire.jpg" width="96" alt="Fire Demon" title="TARFIRE" /> | 3 | `TARFIRE` | Fire Demon | Taros |
| <img src="img/tak-units/tarwitch.jpg" width="96" alt="Weather Witch" title="TARWITCH" /> | 4 | `TARWITCH` | Weather Witch | Taros |
| <img src="img/tak-units/tartb.jpg" width="96" alt="Dark Mason" title="TARTB" /> | 5 | `TARTB` | Dark Mason | Taros |
| <img src="img/tak-units/tarhand.jpg" width="96" alt="Dark Hand" title="tarhand" /> | 6 | `TARHAND` | Dark Hand | Taros |


<sub><b>7</b> buildable units.</sub>
</td>
</tr>
</table>


#### `TARHELL` — Temple

_Taros_

<table>
<tr>
<td valign="top" width="160"><img src="img/tak-units/tarhell.jpg" width="128" alt="Temple" title="TARHELL" /><br/><sub><code>TARHELL</code></sub></td>
<td>

| | Priority | Code | Name | Description |
|:-:|---------:|------|------|-------------|
| <img src="img/tak-units/tarlich.jpg" width="96" alt="Lich" title="TARLICH" /> | 1 | `TARLICH` | Lich | Taros |
| <img src="img/tak-units/tarspout.jpg" width="96" alt="Fire Spout" title="TARSPOUT" /> | 2 | `TARSPOUT` | Fire Spout | Taros |
| <img src="img/tak-units/tardemon.jpg" width="96" alt="Blade Demon" title="TARDEMON" /> | 3 | `TARDEMON` | Blade Demon | Taros |
| <img src="img/tak-units/tarmage.jpg" width="96" alt="Fire Mage" title="TARMAGE" /> | 4 | `TARMAGE` | Fire Mage | Taros |
| <img src="img/tak-units/tarmind.jpg" width="96" alt="Mind Mage" title="TARMIND" /> | 5 | `TARMIND` | Mind Mage | Taros |
| <img src="img/tak-units/tarknigh.jpg" width="96" alt="Sky Knight" title="TARKNIGH" /> | 6 | `TARKNIGH` | Sky Knight | Taros |
| <img src="img/tak-units/tartb.jpg" width="96" alt="Dark Mason" title="TARTB" /> | 7 | `TARTB` | Dark Mason | Taros |
| <img src="img/tak-units/tarpries.jpg" width="96" alt="Dark Priest" title="TARPRIES" /> | 8 | `TARPRIES` | Dark Priest | Taros |


<sub><b>9</b> buildable units.</sub>
</td>
</tr>
</table>


#### `TARTB` — Dark Mason

_Taros_

<table>
<tr>
<td valign="top" width="160"><img src="img/tak-units/tartb.jpg" width="128" alt="Dark Mason" title="TARTB" /><br/><sub><code>TARTB</code></sub></td>
<td>

| | Priority | Code | Name | Description |
|:-:|---------:|------|------|-------------|
| <img src="img/tak-units/tarwall.jpg" width="96" alt="Wall" title="TARWALL" /> | 1 | `TARWALL` | Wall | Taros |
| <img src="img/tak-units/tarlode.jpg" width="96" alt="Lodestone" title="tarlode" /> | 2 | `TARLODE` | Lodestone | Taros |
| <img src="img/tak-units/tarcage.jpg" width="96" alt="Caged Demon" title="TARCAGE" /> | 3 | `TARCAGE` | Caged Demon | Taros |
| <img src="img/tak-units/tarsh.jpg" width="96" alt="Mage Tower" title="TARSH" /> | 4 | `TARSH` | Mage Tower | Taros |
| <img src="img/tak-units/tarcastl.jpg" width="96" alt="Cabal" title="TARCASTL" /> | 5 | `TARCASTL` | Cabal | Taros |
| <img src="img/tak-units/tardung.jpg" width="96" alt="Abyss" title="TARDUNG" /> | 6 | `TARDUNG` | Abyss | Taros |
| <img src="img/tak-units/tarhell.jpg" width="96" alt="Temple" title="TARHELL" /> | 7 | `TARHELL` | Temple | Taros |


<sub><b>7</b> buildable units.</sub>
</td>
</tr>
</table>


---

## VER — Veruna

7 builders across 4 tiers.


### Veruna — Monarch

#### `VERFLAG` — Flagship

_Veruna_

<table>
<tr>
<td valign="top" width="160"><img src="img/tak-units/verflag.jpg" width="128" alt="Flagship" title="VERFLAG" /><br/><sub><code>VERFLAG</code></sub></td>
<td>

| | Priority | Code | Name | Description |
|:-:|---------:|------|------|-------------|
| <img src="img/tak-units/verlode.jpg" width="96" alt="Lodestone" title="verlode" /> | 1 | `VERLODE` | Lodestone | Veruna |
| <img src="img/tak-units/verfltwr.jpg" width="96" alt="Floating Tower" title="VERFLTWR" /> | 2 | `VERFLTWR` | Floating Tower | Veruna |
| <img src="img/tak-units/verkeep.jpg" width="96" alt="Enclave" title="VERKEEP" /> | 3 | `VERKEEP` | Enclave | Veruna |
| <img src="img/tak-units/verasy.jpg" width="96" alt="Sea Fort" title="VERASY" /> | 4 | `VERASY` | Sea Fort | Veruna |


<sub><b>4</b> buildable units.</sub>
</td>
</tr>
</table>


#### `VERLIEGE` — Priestess

_Veruna_

<table>
<tr>
<td valign="top" width="160"><img src="img/tak-units/verliege.jpg" width="128" alt="Priestess" title="VERLIEGE" /><br/><sub><code>VERLIEGE</code></sub></td>
<td>

| | Priority | Code | Name | Description |
|:-:|---------:|------|------|-------------|
| <img src="img/tak-units/verwall.jpg" width="96" alt="Wall" title="VERWALL" /> | 1 | `VERWALL` | Wall | Veruna |
| <img src="img/tak-units/verlode.jpg" width="96" alt="Lodestone" title="verlode" /> | 2 | `VERLODE` | Lodestone | Veruna |
| <img src="img/tak-units/verat.jpg" width="96" alt="Guard Tower" title="VERAT" /> | 3 | `VERAT` | Guard Tower | Veruna |
| <img src="img/tak-units/vermort.jpg" width="96" alt="Mortar" title="VERMORT" /> | 4 | `VERMORT` | Mortar | Veruna |
| <img src="img/tak-units/vertower.jpg" width="96" alt="Bastion" title="VERTOWER" /> | 5 | `VERTOWER` | Bastion | Veruna |
| <img src="img/tak-units/verkeep.jpg" width="96" alt="Enclave" title="VERKEEP" /> | 6 | `VERKEEP` | Enclave | Veruna |
| <img src="img/tak-units/verasy.jpg" width="96" alt="Sea Fort" title="VERASY" /> | 7 | `VERASY` | Sea Fort | Veruna |
| <img src="img/tak-units/vercastl.jpg" width="96" alt="Citadel" title="VERCASTL" /> | 8 | `VERCASTL` | Citadel | Veruna |


<sub><b>9</b> buildable units.</sub>
</td>
</tr>
</table>



### Veruna — Castle & keep

#### `VERCASTL` — Citadel

_Veruna_

<table>
<tr>
<td valign="top" width="160"><img src="img/tak-units/vercastl.jpg" width="128" alt="Citadel" title="VERCASTL" /><br/><sub><code>VERCASTL</code></sub></td>
<td>

| | Priority | Code | Name | Description |
|:-:|---------:|------|------|-------------|
| <img src="img/tak-units/verbers.jpg" width="96" alt="Berserker" title="VERBERS" /> | 1 | `VERBERS` | Berserker | Veruna |
| <img src="img/tak-units/vermusk.jpg" width="96" alt="Musketeer" title="VERMUSK" /> | 2 | `VERMUSK` | Musketeer | Veruna |
| <img src="img/tak-units/vercrus.jpg" width="96" alt="Crusader" title="VERCRUS" /> | 3 | `VERCRUS` | Crusader | Veruna |
| <img src="img/tak-units/verknigh.jpg" width="96" alt="Amazon Knight" title="VERKNIGH" /> | 4 | `VERKNIGH` | Amazon Knight | Veruna |
| <img src="img/tak-units/verball.jpg" width="96" alt="Dirigible" title="VERBALL" /> | 5 | `VERBALL` | Dirigible | Veruna |
| <img src="img/tak-units/verliege.jpg" width="96" alt="Priestess" title="VERLIEGE" /> | 6 | `VERLIEGE` | Priestess | Veruna |
| <img src="img/tak-units/verlihr.jpg" width="96" alt="Priest of Lihr" title="VERLIHR" /> | 7 | `VERLIHR` | Priest of Lihr | Veruna |


<sub><b>8</b> buildable units.</sub>
</td>
</tr>
</table>


#### `VERKEEP` — Enclave

_Veruna_

<table>
<tr>
<td valign="top" width="160"><img src="img/tak-units/verkeep.jpg" width="128" alt="Enclave" title="VERKEEP" /><br/><sub><code>VERKEEP</code></sub></td>
<td>

| | Priority | Code | Name | Description |
|:-:|---------:|------|------|-------------|
| <img src="img/tak-units/verpar.jpg" width="96" alt="Parrot" title="verpar" /> | 1 | `VERPAR` | Parrot | Veruna |
| <img src="img/tak-units/versword.jpg" width="96" alt="Warrior" title="VERSWORD" /> | 2 | `VERSWORD` | Warrior | Veruna |
| <img src="img/tak-units/verarch.jpg" width="96" alt="Crossbowman" title="VERARCH" /> | 3 | `VERARCH` | Crossbowman | Veruna |
| <img src="img/tak-units/verpult.jpg" width="96" alt="Catapult" title="VERPULT" /> | 4 | `VERPULT` | Catapult | Veruna |
| <img src="img/tak-units/vermer.jpg" width="96" alt="Mer Warrior" title="VERMER" /> | 5 | `VERMER` | Mer Warrior | Veruna |


<sub><b>6</b> buildable units.</sub>
</td>
</tr>
</table>



### Veruna — Spellcaster trainers

#### `VERMAGE` — Kirenna

_Veruna_

<table>
<tr>
<td valign="top" width="160"><img src="img/tak-units/vermage.jpg" width="128" alt="Kirenna" title="VERMAGE" /><br/><sub><code>VERMAGE</code></sub></td>
<td>

| | Priority | Code | Name | Description |
|:-:|---------:|------|------|-------------|
| <img src="img/tak-units/verwall.jpg" width="96" alt="Wall" title="VERWALL" /> | 1 | `VERWALL` | Wall | Veruna |
| <img src="img/tak-units/verlode.jpg" width="96" alt="Lodestone" title="verlode" /> | 2 | `VERLODE` | Lodestone | Veruna |
| <img src="img/tak-units/verngate.jpg" width="96" alt="Gate" title="VERNGATE" /> | 3 | `VERNGATE` | Gate | Veruna |
| <img src="img/tak-units/verat.jpg" width="96" alt="Guard Tower" title="VERAT" /> | 4 | `VERAT` | Guard Tower | Veruna |
| <img src="img/tak-units/verkeep.jpg" width="96" alt="Enclave" title="VERKEEP" /> | 5 | `VERKEEP` | Enclave | Veruna |
| <img src="img/tak-units/verasy.jpg" width="96" alt="Sea Fort" title="VERASY" /> | 6 | `VERASY` | Sea Fort | Veruna |
| <img src="img/tak-units/vergod.jpg" width="96" alt="Angel of Lihr" title="VERGOD" /> | 10 | `VERGOD` | Angel of Lihr | Veruna |


<sub><b>7</b> buildable units.</sub>
</td>
</tr>
</table>



### Veruna — Other trainers

#### `VERASY` — Sea Fort

_Veruna_

<table>
<tr>
<td valign="top" width="160"><img src="img/tak-units/verasy.jpg" width="128" alt="Sea Fort" title="VERASY" /><br/><sub><code>VERASY</code></sub></td>
<td>

| | Priority | Code | Name | Description |
|:-:|---------:|------|------|-------------|
| <img src="img/tak-units/verscout.jpg" width="96" alt="Skiff" title="VERSCOUT" /> | 1 | `VERSCOUT` | Skiff | Veruna |
| <img src="img/tak-units/verharp.jpg" width="96" alt="Harpoon Ship" title="VERHARP" /> | 2 | `VERHARP` | Harpoon Ship | Veruna |
| <img src="img/tak-units/vertrans.jpg" width="96" alt="Transport Ship" title="VERTRANS" /> | 3 | `VERTRANS` | Transport Ship | Veruna |
| <img src="img/tak-units/verman.jpg" width="96" alt="Man of War" title="VERMAN" /> | 4 | `VERMAN` | Man of War | Veruna |
| <img src="img/tak-units/vertre.jpg" width="96" alt="Trebuchet Ship" title="VERTRE" /> | 5 | `VERTRE` | Trebuchet Ship | Veruna |
| <img src="img/tak-units/verflag.jpg" width="96" alt="Flagship" title="VERFLAG" /> | 6 | `VERFLAG` | Flagship | Veruna |


<sub><b>6</b> buildable units.</sub>
</td>
</tr>
</table>


#### `VERLIHR` — Priest of Lihr

_Veruna_

<table>
<tr>
<td valign="top" width="160"><img src="img/tak-units/verlihr.jpg" width="128" alt="Priest of Lihr" title="VERLIHR" /><br/><sub><code>VERLIHR</code></sub></td>
<td>

| | Priority | Code | Name | Description |
|:-:|---------:|------|------|-------------|
| <img src="img/tak-units/verpill.jpg" width="96" alt="Pillar of Light" title="verpill" /> | 1 | `VERPILL` | Pillar of Light | Veruna |
| <img src="img/tak-units/vermana.jpg" width="96" alt="Divine Lodestone" title="VERMANA" /> | 2 | `VERMANA` | Divine Lodestone | Veruna |
| <img src="img/tak-units/verdrag.jpg" width="96" alt="Sea Dragon" title="VERDRAG" /> | 3 | `VERDRAG` | Sea Dragon | Veruna |


<sub><b>4</b> buildable units.</sub>
</td>
</tr>
</table>


---

## ZON — Zhon

6 builders across 3 tiers.


### Zhon — Monarch

#### `ZONHAND` — Beast Handler

_Zhon_

<table>
<tr>
<td valign="top" width="160"><img src="img/tak-units/zonhand.jpg" width="128" alt="Beast Handler" title="ZONHAND" /><br/><sub><code>ZONHAND</code></sub></td>
<td>

| | Priority | Code | Name | Description |
|:-:|---------:|------|------|-------------|
| <img src="img/tak-units/zongob.jpg" width="96" alt="Goblin" title="ZONGOB" /> | 1 | `ZONGOB` | Goblin | Zhon |
| <img src="img/tak-units/zonfire.jpg" width="96" alt="Sacred Fire" title="zonfire" /> | 2 | `ZONFIRE` | Sacred Fire | Zhon |
| <img src="img/tak-units/zonbat.jpg" width="96" alt="Bat" title="ZONBAT" /> | 3 | `ZONBAT` | Bat | Zhon |
| <img src="img/tak-units/zonter.jpg" width="96" alt="Hunter" title="zonter" /> | 4 | `ZONTER` | Hunter | Zhon |
| <img src="img/tak-units/zontroll.jpg" width="96" alt="Troll" title="ZONTROLL" /> | 5 | `ZONTROLL` | Troll | Zhon |
| <img src="img/tak-units/zonlode.jpg" width="96" alt="Lodestone" title="zonlode" /> | 6 | `ZONLODE` | Lodestone | Zhon |
| <img src="img/tak-units/zontrain.jpg" width="96" alt="Beast Tamer" title="ZONTRAIN" /> | 7 | `ZONTRAIN` | Beast Tamer | Zhon |


<sub><b>8</b> buildable units.</sub>
</td>
</tr>
</table>


#### `ZONLORD` — Beast Lord

_Zhon_

<table>
<tr>
<td valign="top" width="160"><img src="img/tak-units/zonlord.jpg" width="128" alt="Beast Lord" title="ZONLORD" /><br/><sub><code>ZONLORD</code></sub></td>
<td>

| | Priority | Code | Name | Description |
|:-:|---------:|------|------|-------------|
| <img src="img/tak-units/zonlode.jpg" width="96" alt="Lodestone" title="zonlode" /> | 1 | `ZONLODE` | Lodestone | Zhon |
| <img src="img/tak-units/zonroc.jpg" width="96" alt="Roc" title="ZONROC" /> | 2 | `ZONROC` | Roc | Zhon |
| <img src="img/tak-units/zonflies.jpg" width="96" alt="Wisp" title="ZONFLIES" /> | 3 | `ZONFLIES` | Wisp | Zhon |
| <img src="img/tak-units/zonorc.jpg" width="96" alt="Jungle Orc" title="ZONORC" /> | 4 | `ZONORC` | Jungle Orc | Zhon |
| <img src="img/tak-units/zongiant.jpg" width="96" alt="Stone Giant" title="ZONGIANT" /> | 5 | `ZONGIANT` | Stone Giant | Zhon |
| <img src="img/tak-units/zondrake.jpg" width="96" alt="Drake" title="ZONDRAKE" /> | 6 | `ZONDRAKE` | Drake | Zhon |
| <img src="img/tak-units/zontrain.jpg" width="96" alt="Beast Tamer" title="ZONTRAIN" /> | 7 | `ZONTRAIN` | Beast Tamer | Zhon |
| <img src="img/tak-units/zonsham.jpg" width="96" alt="Shaman" title="ZONSHAM" /> | 8 | `ZONSHAM` | Shaman | Zhon |


<sub><b>8</b> buildable units.</sub>
</td>
</tr>
</table>



### Zhon — Spellcaster trainers

#### `ZONHURT` — Injured Thirsha

_Zhon_

<table>
<tr>
<td valign="top" width="160">—<br/><sub><code>ZONHURT</code></sub></td>
<td>

| | Priority | Code | Name | Description |
|:-:|---------:|------|------|-------------|
| <img src="img/tak-units/zonglyph.jpg" width="96" alt="Death Totem" title="ZONGLYPH" /> | 0 | `ZONGLYPH` | Death Totem | Zhon |
| <img src="img/tak-units/zonfire.jpg" width="96" alt="Sacred Fire" title="zonfire" /> | 1 | `ZONFIRE` | Sacred Fire | Zhon |
| <img src="img/tak-units/zonlode.jpg" width="96" alt="Lodestone" title="zonlode" /> | 2 | `ZONLODE` | Lodestone | Zhon |
| <img src="img/tak-units/zonhand.jpg" width="96" alt="Beast Handler" title="ZONHAND" /> | 3 | `ZONHAND` | Beast Handler | Zhon |


<sub><b>4</b> buildable units.</sub>
</td>
</tr>
</table>


#### `ZONSHAM` — Shaman

_Zhon_

<table>
<tr>
<td valign="top" width="160"><img src="img/tak-units/zonsham.jpg" width="128" alt="Shaman" title="ZONSHAM" /><br/><sub><code>ZONSHAM</code></sub></td>
<td>

| | Priority | Code | Name | Description |
|:-:|---------:|------|------|-------------|
| <img src="img/tak-units/zonmana.jpg" width="96" alt="Divine Lodestone" title="ZONMANA" /> | 1 | `ZONMANA` | Divine Lodestone | Zhon |
| <img src="img/tak-units/zondrag.jpg" width="96" alt="Ancient Dragon" title="ZONDRAG" /> | 2 | `ZONDRAG` | Ancient Dragon | Zhon |


<sub><b>4</b> buildable units.</sub>
</td>
</tr>
</table>



### Zhon — Other trainers

#### `ZONHUNT` — Thirsha

_Zhon_

<table>
<tr>
<td valign="top" width="160"><img src="img/tak-units/zonhunt.jpg" width="128" alt="Thirsha" title="ZONHUNT" /><br/><sub><code>ZONHUNT</code></sub></td>
<td>

| | Priority | Code | Name | Description |
|:-:|---------:|------|------|-------------|
| <img src="img/tak-units/zonglyph.jpg" width="96" alt="Death Totem" title="ZONGLYPH" /> | 0 | `ZONGLYPH` | Death Totem | Zhon |
| <img src="img/tak-units/zonfire.jpg" width="96" alt="Sacred Fire" title="zonfire" /> | 1 | `ZONFIRE` | Sacred Fire | Zhon |
| <img src="img/tak-units/zonlode.jpg" width="96" alt="Lodestone" title="zonlode" /> | 2 | `ZONLODE` | Lodestone | Zhon |
| <img src="img/tak-units/zonhand.jpg" width="96" alt="Beast Handler" title="ZONHAND" /> | 3 | `ZONHAND` | Beast Handler | Zhon |
| <img src="img/tak-units/zongod.jpg" width="96" alt="Wrath of Tammuz" title="ZONGOD" /> | 10 | `ZONGOD` | Wrath of Tammuz | Zhon |


<sub><b>5</b> buildable units.</sub>
</td>
</tr>
</table>


#### `ZONTRAIN` — Beast Tamer

_Zhon_

<table>
<tr>
<td valign="top" width="160"><img src="img/tak-units/zontrain.jpg" width="128" alt="Beast Tamer" title="ZONTRAIN" /><br/><sub><code>ZONTRAIN</code></sub></td>
<td>

| | Priority | Code | Name | Description |
|:-:|---------:|------|------|-------------|
| <img src="img/tak-units/zonlode.jpg" width="96" alt="Lodestone" title="zonlode" /> | 1 | `ZONLODE` | Lodestone | Zhon |
| <img src="img/tak-units/zonkrak.jpg" width="96" alt="Kraken" title="ZONKRAK" /> | 2 | `ZONKRAK` | Kraken | Zhon |
| <img src="img/tak-units/zongryp.jpg" width="96" alt="Gryphon" title="ZONGRYP" /> | 3 | `ZONGRYP` | Gryphon | Zhon |
| <img src="img/tak-units/zonwolf.jpg" width="96" alt="Spirit Wolf" title="ZONWOLF" /> | 4 | `ZONWOLF` | Spirit Wolf | Zhon |
| <img src="img/tak-units/zonharp.jpg" width="96" alt="Harpy" title="ZONHARP" /> | 5 | `ZONHARP` | Harpy | Zhon |
| <img src="img/tak-units/zonglyph.jpg" width="96" alt="Death Totem" title="ZONGLYPH" /> | 6 | `ZONGLYPH` | Death Totem | Zhon |
| <img src="img/tak-units/zonhand.jpg" width="96" alt="Beast Handler" title="ZONHAND" /> | 7 | `ZONHAND` | Beast Handler | Zhon |
| <img src="img/tak-units/zonlord.jpg" width="96" alt="Beast Lord" title="ZONLORD" /> | 8 | `ZONLORD` | Beast Lord | Zhon |


<sub><b>9</b> buildable units.</sub>
</td>
</tr>
</table>


---

## CRE — Creon

6 builders across 1 tiers.


### Creon — Other trainers

#### `CREACAD` — Academy

_Creon_

<table>
<tr>
<td valign="top" width="160"><img src="img/tak-units/creacad.jpg" width="128" alt="Academy" title="CREACAD" /><br/><sub><code>CREACAD</code></sub></td>
<td>

| | Priority | Code | Name | Description |
|:-:|---------:|------|------|-------------|
| <img src="img/tak-units/creshoc.jpg" width="96" alt="Shock Trooper" title="CRESHOC" /> | 1 | `CRESHOC` | Shock Trooper | Creon |
| <img src="img/tak-units/crebeas.jpg" width="96" alt="Beast Rider" title="CREBEAS" /> | 2 | `CREBEAS` | Beast Rider | Creon |
| <img src="img/tak-units/credrag.jpg" width="96" alt="Neo Dragon" title="CREDRAG" /> | 3 | `CREDRAG` | Neo Dragon | Creon |
| <img src="img/tak-units/crechie.jpg" width="96" alt="Chief Engineer" title="CRECHIE" /> | 4 | `CRECHIE` | Chief Engineer | Creon |


<sub><b>4</b> buildable units.</sub>
</td>
</tr>
</table>


#### `CRECHIE` — Chief Engineer

_Creon_

<table>
<tr>
<td valign="top" width="160"><img src="img/tak-units/crechie.jpg" width="128" alt="Chief Engineer" title="CRECHIE" /><br/><sub><code>CRECHIE</code></sub></td>
<td>

| | Priority | Code | Name | Description |
|:-:|---------:|------|------|-------------|
| <img src="img/tak-units/cremana.jpg" width="96" alt="Mana Amplifier" title="CREMANA" /> | 1 | `CREMANA` | Mana Amplifier | Creon |
| <img src="img/tak-units/creaeri.jpg" width="96" alt="Aerial Juggernaut" title="CREAERI" /> | 2 | `CREAERI` | Aerial Juggernaut | Creon |
| <img src="img/tak-units/cresmit.jpg" width="96" alt="Smithy" title="CRESMIT" /> | 3 | `CRESMIT` | Smithy | Creon |
| <img src="img/tak-units/creacad.jpg" width="96" alt="Academy" title="CREACAD" /> | 4 | `CREACAD` | Academy | Creon |


<sub><b>4</b> buildable units.</sub>
</td>
</tr>
</table>


#### `CREMECH` — Mechanic

_Creon_

<table>
<tr>
<td valign="top" width="160"><img src="img/tak-units/cremech.jpg" width="128" alt="Mechanic" title="CREMECH" /><br/><sub><code>CREMECH</code></sub></td>
<td>

| | Priority | Code | Name | Description |
|:-:|---------:|------|------|-------------|
| <img src="img/tak-units/crewall.jpg" width="96" alt="Wall" title="CREWALL" /> | 1 | `CREWALL` | Wall | Creon |
| <img src="img/tak-units/crelode.jpg" width="96" alt="Mana Refinery" title="CRELODE" /> | 2 | `CRELODE` | Mana Refinery | Creon |
| <img src="img/tak-units/cregatl.jpg" width="96" alt="Gatling Crossbow" title="CREGATL" /> | 3 | `CREGATL` | Gatling Crossbow | Creon |
| <img src="img/tak-units/crebomb.jpg" width="96" alt="Bomb Sprinkler" title="CREBOMB" /> | 4 | `CREBOMB` | Bomb Sprinkler | Creon |
| <img src="img/tak-units/crepris.jpg" width="96" alt="Prismatic Mirror" title="CREPRIS" /> | 5 | `CREPRIS` | Prismatic Mirror | Creon |
| <img src="img/tak-units/cresmit.jpg" width="96" alt="Smithy" title="CRESMIT" /> | 6 | `CRESMIT` | Smithy | Creon |
| <img src="img/tak-units/crenavy.jpg" width="96" alt="Navy Yard" title="CRENAVY" /> | 7 | `CRENAVY` | Navy Yard | Creon |
| <img src="img/tak-units/creacad.jpg" width="96" alt="Academy" title="CREACAD" /> | 8 | `CREACAD` | Academy | Creon |


<sub><b>8</b> buildable units.</sub>
</td>
</tr>
</table>


#### `CRENAVY` — Navy Yard

_Creon_

<table>
<tr>
<td valign="top" width="160"><img src="img/tak-units/crenavy.jpg" width="128" alt="Navy Yard" title="CRENAVY" /><br/><sub><code>CRENAVY</code></sub></td>
<td>

| | Priority | Code | Name | Description |
|:-:|---------:|------|------|-------------|
| <img src="img/tak-units/cresubm.jpg" width="96" alt="Submersible" title="CRESUBM" /> | 1 | `CRESUBM` | Submersible | Creon |
| <img src="img/tak-units/crester.jpg" width="96" alt="Stern Wheeler" title="CRESTER" /> | 2 | `CRESTER` | Stern Wheeler | Creon |
| <img src="img/tak-units/creiron.jpg" width="96" alt="Iron Clad" title="CREIRON" /> | 3 | `CREIRON` | Iron Clad | Creon |


<sub><b>3</b> buildable units.</sub>
</td>
</tr>
</table>


#### `CRESAGE` — Sage

_Creon_

<table>
<tr>
<td valign="top" width="160"><img src="img/tak-units/cresage.jpg" width="128" alt="Sage" title="CRESAGE" /><br/><sub><code>CRESAGE</code></sub></td>
<td>

| | Priority | Code | Name | Description |
|:-:|---------:|------|------|-------------|
| <img src="img/tak-units/crewall.jpg" width="96" alt="Wall" title="CREWALL" /> | 1 | `CREWALL` | Wall | Creon |
| <img src="img/tak-units/crelode.jpg" width="96" alt="Mana Refinery" title="CRELODE" /> | 2 | `CRELODE` | Mana Refinery | Creon |
| <img src="img/tak-units/cregate.jpg" width="96" alt="Gate" title="CREGATE" /> | 3 | `CREGATE` | Gate | Creon |
| <img src="img/tak-units/cregatl.jpg" width="96" alt="Gatling Crossbow" title="CREGATL" /> | 4 | `CREGATL` | Gatling Crossbow | Creon |
| <img src="img/tak-units/cresmit.jpg" width="96" alt="Smithy" title="CRESMIT" /> | 5 | `CRESMIT` | Smithy | Creon |
| <img src="img/tak-units/crenavy.jpg" width="96" alt="Navy Yard" title="CRENAVY" /> | 6 | `CRENAVY` | Navy Yard | Creon |
| <img src="img/tak-units/cregod.jpg" width="96" alt="Ghost of Garacaius" title="CREGOD" /> | 10 | `CREGOD` | Ghost of Garacaius | Creon |


<sub><b>7</b> buildable units.</sub>
</td>
</tr>
</table>


#### `CRESMIT` — Smithy

_Creon_

<table>
<tr>
<td valign="top" width="160"><img src="img/tak-units/cresmit.jpg" width="128" alt="Smithy" title="CRESMIT" /><br/><sub><code>CRESMIT</code></sub></td>
<td>

| | Priority | Code | Name | Description |
|:-:|---------:|------|------|-------------|
| <img src="img/tak-units/crebarn.jpg" width="96" alt="Barnstormer" title="CREBARN" /> | 1 | `CREBARN` | Barnstormer | Creon |
| <img src="img/tak-units/creauto.jpg" width="96" alt="Automaton" title="CREAUTO" /> | 2 | `CREAUTO` | Automaton | Creon |
| <img src="img/tak-units/crefire.jpg" width="96" alt="Fire Wagon" title="CREFIRE" /> | 3 | `CREFIRE` | Fire Wagon | Creon |
| <img src="img/tak-units/cretort.jpg" width="96" alt="Tortoise" title="CRETORT" /> | 4 | `CRETORT` | Tortoise | Creon |
| <img src="img/tak-units/cremech.jpg" width="96" alt="Mechanic" title="CREMECH" /> | 5 | `CREMECH` | Mechanic | Creon |


<sub><b>5</b> buildable units.</sub>
</td>
</tr>
</table>


---

## Reverse index: who can build each unit

Sorted alphabetically. For each buildable unit, the constructors that
can produce it — each shown with its portrait and code.

### Aramon buildables — 29 units

<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/araarch.jpg" width="128" alt="Archer" title="ARAARCH" /><br/><b><code>ARAARCH</code></b><br/><sub>Archer</sub>
</td>
<td valign="top">
<b>ARA</b> · built by <b>1</b> constructor · <em>Aramon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/arakeep.jpg" width="96" alt="Barracks" title="ARAKEEP" /><br/><code>ARAKEEP</code><br/><sub>Barracks</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/araat.jpg" width="128" alt="Watch Tower" title="ARAAT" /><br/><b><code>ARAAT</code></b><br/><sub>Watch Tower</sub>
</td>
<td valign="top">
<b>ARA</b> · built by <b>3</b> constructors · <em>Aramon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/arabuild.jpg" width="96" alt="Mage Builder" title="ARABUILD" /><br/><code>ARABUILD</code><br/><sub>Mage Builder</sub></td><td valign="top" align="center" width="128"><img src="img/tak-units/arafly.jpg" width="96" alt="Flying Builder" title="arafly" /><br/><code>arafly</code><br/><sub>Flying Builder</sub></td><td valign="top" align="center" width="128"><img src="img/tak-units/araking.jpg" width="96" alt="Elsin" title="ARAKING" /><br/><code>ARAKING</code><br/><sub>Elsin</sub></td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/arabow.jpg" width="128" alt="Mage Archer" title="ARABOW" /><br/><b><code>ARABOW</code></b><br/><sub>Mage Archer</sub>
</td>
<td valign="top">
<b>ARA</b> · built by <b>1</b> constructor · <em>Aramon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/aracastl.jpg" width="96" alt="Keep" title="ARACASTL" /><br/><code>ARACASTL</code><br/><sub>Keep</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/arabroad.jpg" width="128" alt="Barbarian" title="ARABROAD" /><br/><b><code>ARABROAD</code></b><br/><sub>Barbarian</sub>
</td>
<td valign="top">
<b>ARA</b> · built by <b>1</b> constructor · <em>Aramon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/aracastl.jpg" width="96" alt="Keep" title="ARACASTL" /><br/><code>ARACASTL</code><br/><sub>Keep</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/arabuild.jpg" width="128" alt="Mage Builder" title="ARABUILD" /><br/><b><code>ARABUILD</code></b><br/><sub>Mage Builder</sub>
</td>
<td valign="top">
<b>ARA</b> · built by <b>2</b> constructors · <em>Aramon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/aracastl.jpg" width="96" alt="Keep" title="ARACASTL" /><br/><code>ARACASTL</code><br/><sub>Keep</sub></td><td valign="top" align="center" width="128"><img src="img/tak-units/arakeep.jpg" width="96" alt="Barracks" title="ARAKEEP" /><br/><code>ARAKEEP</code><br/><sub>Barracks</sub></td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/aracan.jpg" width="128" alt="Cannoneer" title="ARACAN" /><br/><b><code>ARACAN</code></b><br/><sub>Cannoneer</sub>
</td>
<td valign="top">
<b>ARA</b> · built by <b>1</b> constructor · <em>Aramon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/aracastl.jpg" width="96" alt="Keep" title="ARACASTL" /><br/><code>ARACASTL</code><br/><sub>Keep</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/aracastl.jpg" width="128" alt="Keep" title="ARACASTL" /><br/><b><code>ARACASTL</code></b><br/><sub>Keep</sub>
</td>
<td valign="top">
<b>ARA</b> · built by <b>2</b> constructors · <em>Aramon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/arabuild.jpg" width="96" alt="Mage Builder" title="ARABUILD" /><br/><code>ARABUILD</code><br/><sub>Mage Builder</sub></td><td valign="top" align="center" width="128"><img src="img/tak-units/arafly.jpg" width="96" alt="Flying Builder" title="arafly" /><br/><code>arafly</code><br/><sub>Flying Builder</sub></td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/aradrag.jpg" width="128" alt="Gold Dragon" title="ARADRAG" /><br/><b><code>ARADRAG</code></b><br/><sub>Gold Dragon</sub>
</td>
<td valign="top">
<b>ARA</b> · built by <b>1</b> constructor · <em>Aramon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/arapries.jpg" width="96" alt="Acolyte" title="ARAPRIES" /><br/><code>ARAPRIES</code><br/><sub>Acolyte</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/aragod.jpg" width="128" alt="Avatar of Anu" title="ARAGOD" /><br/><b><code>ARAGOD</code></b><br/><sub>Avatar of Anu</sub>
</td>
<td valign="top">
<b>ARA</b> · built by <b>1</b> constructor · <em>Aramon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/araking.jpg" width="96" alt="Elsin" title="ARAKING" /><br/><code>ARAKING</code><br/><sub>Elsin</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/aragren.jpg" width="128" alt="Grenadier" title="ARAGREN" /><br/><b><code>ARAGREN</code></b><br/><sub>Grenadier</sub>
</td>
<td valign="top">
<b>ARA</b> · built by <b>1</b> constructor · <em>Aramon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/arapries.jpg" width="96" alt="Acolyte" title="ARAPRIES" /><br/><code>ARAPRIES</code><br/><sub>Acolyte</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/arakeep.jpg" width="128" alt="Barracks" title="ARAKEEP" /><br/><b><code>ARAKEEP</code></b><br/><sub>Barracks</sub>
</td>
<td valign="top">
<b>ARA</b> · built by <b>3</b> constructors · <em>Aramon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/arabuild.jpg" width="96" alt="Mage Builder" title="ARABUILD" /><br/><code>ARABUILD</code><br/><sub>Mage Builder</sub></td><td valign="top" align="center" width="128"><img src="img/tak-units/arafly.jpg" width="96" alt="Flying Builder" title="arafly" /><br/><code>arafly</code><br/><sub>Flying Builder</sub></td><td valign="top" align="center" width="128"><img src="img/tak-units/araking.jpg" width="96" alt="Elsin" title="ARAKING" /><br/><code>ARAKING</code><br/><sub>Elsin</sub></td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/araknigh.jpg" width="128" alt="Horseman" title="ARAKNIGH" /><br/><b><code>ARAKNIGH</code></b><br/><sub>Horseman</sub>
</td>
<td valign="top">
<b>ARA</b> · built by <b>1</b> constructor · <em>Aramon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/arakeep.jpg" width="96" alt="Barracks" title="ARAKEEP" /><br/><code>ARAKEEP</code><br/><sub>Barracks</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/aralode.jpg" width="128" alt="Lodestone" title="ARALODE" /><br/><b><code>ARALODE</code></b><br/><sub>Lodestone</sub>
</td>
<td valign="top">
<b>ARA</b> · built by <b>3</b> constructors · <em>Aramon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/arabuild.jpg" width="96" alt="Mage Builder" title="ARABUILD" /><br/><code>ARABUILD</code><br/><sub>Mage Builder</sub></td><td valign="top" align="center" width="128"><img src="img/tak-units/arafly.jpg" width="96" alt="Flying Builder" title="arafly" /><br/><code>arafly</code><br/><sub>Flying Builder</sub></td><td valign="top" align="center" width="128"><img src="img/tak-units/araking.jpg" width="96" alt="Elsin" title="ARAKING" /><br/><code>ARAKING</code><br/><sub>Elsin</sub></td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/aramana.jpg" width="128" alt="Divine Lodestone" title="ARAMANA" /><br/><b><code>ARAMANA</code></b><br/><sub>Divine Lodestone</sub>
</td>
<td valign="top">
<b>ARA</b> · built by <b>1</b> constructor · <em>Aramon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/arapries.jpg" width="96" alt="Acolyte" title="ARAPRIES" /><br/><code>ARAPRIES</code><br/><sub>Acolyte</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/arangate.jpg" width="128" alt="Gate" title="ARANGATE" /><br/><b><code>ARANGATE</code></b><br/><sub>Gate</sub>
</td>
<td valign="top">
<b>ARA</b> · built by <b>1</b> constructor · <em>Aramon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/araking.jpg" width="96" alt="Elsin" title="ARAKING" /><br/><code>ARAKING</code><br/><sub>Elsin</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/arapal.jpg" width="128" alt="Knight" title="ARAPAL" /><br/><b><code>ARAPAL</code></b><br/><sub>Knight</sub>
</td>
<td valign="top">
<b>ARA</b> · built by <b>1</b> constructor · <em>Aramon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/aracastl.jpg" width="96" alt="Keep" title="ARACASTL" /><br/><code>ARACASTL</code><br/><sub>Keep</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/arapries.jpg" width="128" alt="Acolyte" title="ARAPRIES" /><br/><b><code>ARAPRIES</code></b><br/><sub>Acolyte</sub>
</td>
<td valign="top">
<b>ARA</b> · built by <b>1</b> constructor · <em>Aramon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/aracastl.jpg" width="96" alt="Keep" title="ARACASTL" /><br/><code>ARACASTL</code><br/><sub>Keep</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/arapult.jpg" width="128" alt="Catapult" title="ARAPULT" /><br/><b><code>ARAPULT</code></b><br/><sub>Catapult</sub>
</td>
<td valign="top">
<b>ARA</b> · built by <b>1</b> constructor · <em>Aramon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/arakeep.jpg" width="96" alt="Barracks" title="ARAKEEP" /><br/><code>ARAKEEP</code><br/><sub>Barracks</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/arasiege.jpg" width="128" alt="Rolling Tower" title="ARASIEGE" /><br/><b><code>ARASIEGE</code></b><br/><sub>Rolling Tower</sub>
</td>
<td valign="top">
<b>ARA</b> · built by <b>1</b> constructor · <em>Aramon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/aracastl.jpg" width="96" alt="Keep" title="ARACASTL" /><br/><code>ARACASTL</code><br/><sub>Keep</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/arasmith.jpg" width="128" alt="Titan" title="ARASMITH" /><br/><b><code>ARASMITH</code></b><br/><sub>Titan</sub>
</td>
<td valign="top">
<b>ARA</b> · built by <b>1</b> constructor · <em>Aramon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/aracastl.jpg" width="96" alt="Keep" title="ARACASTL" /><br/><code>ARACASTL</code><br/><sub>Keep</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/araspy.jpg" width="128" alt="Assassin" title="ARASPY" /><br/><b><code>ARASPY</code></b><br/><sub>Assassin</sub>
</td>
<td valign="top">
<b>ARA</b> · built by <b>1</b> constructor · <em>Aramon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/aracastl.jpg" width="96" alt="Keep" title="ARACASTL" /><br/><code>ARACASTL</code><br/><sub>Keep</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/arassh.jpg" width="128" alt="Stronghold" title="ARASSH" /><br/><b><code>ARASSH</code></b><br/><sub>Stronghold</sub>
</td>
<td valign="top">
<b>ARA</b> · built by <b>2</b> constructors · <em>Aramon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/arabuild.jpg" width="96" alt="Mage Builder" title="ARABUILD" /><br/><code>ARABUILD</code><br/><sub>Mage Builder</sub></td><td valign="top" align="center" width="128"><img src="img/tak-units/arafly.jpg" width="96" alt="Flying Builder" title="arafly" /><br/><code>arafly</code><br/><sub>Flying Builder</sub></td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/arasword.jpg" width="128" alt="Swordsman" title="ARASWORD" /><br/><b><code>ARASWORD</code></b><br/><sub>Swordsman</sub>
</td>
<td valign="top">
<b>ARA</b> · built by <b>1</b> constructor · <em>Aramon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/arakeep.jpg" width="96" alt="Barracks" title="ARAKEEP" /><br/><code>ARAKEEP</code><br/><sub>Barracks</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/aratrans.jpg" width="128" alt="Ark" title="ARATRANS" /><br/><b><code>ARATRANS</code></b><br/><sub>Ark</sub>
</td>
<td valign="top">
<b>ARA</b> · built by <b>1</b> constructor · <em>Aramon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/araking.jpg" width="96" alt="Elsin" title="ARAKING" /><br/><code>ARAKING</code><br/><sub>Elsin</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/aratre.jpg" width="128" alt="Trebuchet" title="ARATRE" /><br/><b><code>ARATRE</code></b><br/><sub>Trebuchet</sub>
</td>
<td valign="top">
<b>ARA</b> · built by <b>2</b> constructors · <em>Aramon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/arabuild.jpg" width="96" alt="Mage Builder" title="ARABUILD" /><br/><code>ARABUILD</code><br/><sub>Mage Builder</sub></td><td valign="top" align="center" width="128"><img src="img/tak-units/arafly.jpg" width="96" alt="Flying Builder" title="arafly" /><br/><code>arafly</code><br/><sub>Flying Builder</sub></td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/arawall.jpg" width="128" alt="Wall" title="ARAWALL" /><br/><b><code>ARAWALL</code></b><br/><sub>Wall</sub>
</td>
<td valign="top">
<b>ARA</b> · built by <b>3</b> constructors · <em>Aramon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/arabuild.jpg" width="96" alt="Mage Builder" title="ARABUILD" /><br/><code>ARABUILD</code><br/><sub>Mage Builder</sub></td><td valign="top" align="center" width="128"><img src="img/tak-units/arafly.jpg" width="96" alt="Flying Builder" title="arafly" /><br/><code>arafly</code><br/><sub>Flying Builder</sub></td><td valign="top" align="center" width="128"><img src="img/tak-units/araking.jpg" width="96" alt="Elsin" title="ARAKING" /><br/><code>ARAKING</code><br/><sub>Elsin</sub></td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/arawar.jpg" width="128" alt="War Galley" title="ARAWAR" /><br/><b><code>ARAWAR</code></b><br/><sub>War Galley</sub>
</td>
<td valign="top">
<b>ARA</b> · built by <b>2</b> constructors · <em>Aramon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/arabuild.jpg" width="96" alt="Mage Builder" title="ARABUILD" /><br/><code>ARABUILD</code><br/><sub>Mage Builder</sub></td><td valign="top" align="center" width="128"><img src="img/tak-units/arafly.jpg" width="96" alt="Flying Builder" title="arafly" /><br/><code>arafly</code><br/><sub>Flying Builder</sub></td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/arafast.jpg" width="128" alt="Spyhawk" title="arafast" /><br/><b><code>arafast</code></b><br/><sub>Spyhawk</sub>
</td>
<td valign="top">
<b>ARA</b> · built by <b>1</b> constructor · <em>Aramon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/arakeep.jpg" width="96" alt="Barracks" title="ARAKEEP" /><br/><code>ARAKEEP</code><br/><sub>Barracks</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/arafly.jpg" width="128" alt="Flying Builder" title="arafly" /><br/><b><code>arafly</code></b><br/><sub>Flying Builder</sub>
</td>
<td valign="top">
<b>ARA</b> · built by <b>1</b> constructor · <em>Aramon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/arapries.jpg" width="96" alt="Acolyte" title="ARAPRIES" /><br/><code>ARAPRIES</code><br/><sub>Acolyte</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


### Taros buildables — 32 units

<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/tarang.jpg" width="128" alt="Fallen Angel" title="TARANG" /><br/><b><code>TARANG</code></b><br/><sub>Fallen Angel</sub>
</td>
<td valign="top">
<b>TAR</b> · built by <b>1</b> constructor · <em>Taros</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/tarpries.jpg" width="96" alt="Dark Priest" title="TARPRIES" /><br/><code>TARPRIES</code><br/><sub>Dark Priest</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/tararch.jpg" width="128" alt="Skeleton Archer" title="TARARCH" /><br/><b><code>TARARCH</code></b><br/><sub>Skeleton Archer</sub>
</td>
<td valign="top">
<b>TAR</b> · built by <b>1</b> constructor · <em>Taros</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/tardung.jpg" width="96" alt="Abyss" title="TARDUNG" /><br/><code>TARDUNG</code><br/><sub>Abyss</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/tarbeak.jpg" width="128" alt="Iron Beak" title="TARBEAK" /><br/><b><code>TARBEAK</code></b><br/><sub>Iron Beak</sub>
</td>
<td valign="top">
<b>TAR</b> · built by <b>1</b> constructor · <em>Taros</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/tardung.jpg" width="96" alt="Abyss" title="TARDUNG" /><br/><code>TARDUNG</code><br/><sub>Abyss</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/tarblack.jpg" width="128" alt="Black Knight" title="TARBLACK" /><br/><b><code>TARBLACK</code></b><br/><sub>Black Knight</sub>
</td>
<td valign="top">
<b>TAR</b> · built by <b>1</b> constructor · <em>Taros</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/tarcastl.jpg" width="96" alt="Cabal" title="TARCASTL" /><br/><code>TARCASTL</code><br/><sub>Cabal</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/tarcage.jpg" width="128" alt="Caged Demon" title="TARCAGE" /><br/><b><code>TARCAGE</code></b><br/><sub>Caged Demon</sub>
</td>
<td valign="top">
<b>TAR</b> · built by <b>2</b> constructors · <em>Taros</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/tarnecro.jpg" width="96" alt="Lokken" title="TARNECRO" /><br/><code>TARNECRO</code><br/><sub>Lokken</sub></td><td valign="top" align="center" width="128"><img src="img/tak-units/tartb.jpg" width="96" alt="Dark Mason" title="TARTB" /><br/><code>TARTB</code><br/><sub>Dark Mason</sub></td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/tarcan.jpg" width="128" alt="Rictus" title="TARCAN" /><br/><b><code>TARCAN</code></b><br/><sub>Rictus</sub>
</td>
<td valign="top">
<b>TAR</b> · built by <b>1</b> constructor · <em>Taros</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/tardung.jpg" width="96" alt="Abyss" title="TARDUNG" /><br/><code>TARDUNG</code><br/><sub>Abyss</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/tarcastl.jpg" width="128" alt="Cabal" title="TARCASTL" /><br/><b><code>TARCASTL</code></b><br/><sub>Cabal</sub>
</td>
<td valign="top">
<b>TAR</b> · built by <b>2</b> constructors · <em>Taros</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/tarnecro.jpg" width="96" alt="Lokken" title="TARNECRO" /><br/><code>TARNECRO</code><br/><sub>Lokken</sub></td><td valign="top" align="center" width="128"><img src="img/tak-units/tartb.jpg" width="96" alt="Dark Mason" title="TARTB" /><br/><code>TARTB</code><br/><sub>Dark Mason</sub></td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/tardemon.jpg" width="128" alt="Blade Demon" title="TARDEMON" /><br/><b><code>TARDEMON</code></b><br/><sub>Blade Demon</sub>
</td>
<td valign="top">
<b>TAR</b> · built by <b>1</b> constructor · <em>Taros</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/tarhell.jpg" width="96" alt="Temple" title="TARHELL" /><br/><code>TARHELL</code><br/><sub>Temple</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/tardrag.jpg" width="128" alt="Black Dragon" title="TARDRAG" /><br/><b><code>TARDRAG</code></b><br/><sub>Black Dragon</sub>
</td>
<td valign="top">
<b>TAR</b> · built by <b>1</b> constructor · <em>Taros</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/tarpries.jpg" width="96" alt="Dark Priest" title="TARPRIES" /><br/><code>TARPRIES</code><br/><sub>Dark Priest</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/tardung.jpg" width="128" alt="Abyss" title="TARDUNG" /><br/><b><code>TARDUNG</code></b><br/><sub>Abyss</sub>
</td>
<td valign="top">
<b>TAR</b> · built by <b>2</b> constructors · <em>Taros</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/tarnecro.jpg" width="96" alt="Lokken" title="TARNECRO" /><br/><code>TARNECRO</code><br/><sub>Lokken</sub></td><td valign="top" align="center" width="128"><img src="img/tak-units/tartb.jpg" width="96" alt="Dark Mason" title="TARTB" /><br/><code>TARTB</code><br/><sub>Dark Mason</sub></td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/tarfire.jpg" width="128" alt="Fire Demon" title="TARFIRE" /><br/><b><code>TARFIRE</code></b><br/><sub>Fire Demon</sub>
</td>
<td valign="top">
<b>TAR</b> · built by <b>1</b> constructor · <em>Taros</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/tardung.jpg" width="96" alt="Abyss" title="TARDUNG" /><br/><code>TARDUNG</code><br/><sub>Abyss</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/targarg.jpg" width="128" alt="Gargoyle" title="TARGARG" /><br/><b><code>TARGARG</code></b><br/><sub>Gargoyle</sub>
</td>
<td valign="top">
<b>TAR</b> · built by <b>1</b> constructor · <em>Taros</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/tarcastl.jpg" width="96" alt="Cabal" title="TARCASTL" /><br/><code>TARCASTL</code><br/><sub>Cabal</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/targod.jpg" width="128" alt="Spawn of Belial" title="TARGOD" /><br/><b><code>TARGOD</code></b><br/><sub>Spawn of Belial</sub>
</td>
<td valign="top">
<b>TAR</b> · built by <b>1</b> constructor · <em>Taros</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/tarnecro.jpg" width="96" alt="Lokken" title="TARNECRO" /><br/><code>TARNECRO</code><br/><sub>Lokken</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/tarhell.jpg" width="128" alt="Temple" title="TARHELL" /><br/><b><code>TARHELL</code></b><br/><sub>Temple</sub>
</td>
<td valign="top">
<b>TAR</b> · built by <b>2</b> constructors · <em>Taros</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/tarnecro.jpg" width="96" alt="Lokken" title="TARNECRO" /><br/><code>TARNECRO</code><br/><sub>Lokken</sub></td><td valign="top" align="center" width="128"><img src="img/tak-units/tartb.jpg" width="96" alt="Dark Mason" title="TARTB" /><br/><code>TARTB</code><br/><sub>Dark Mason</sub></td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/tarkam.jpg" width="128" alt="Kamikaze Rat" title="TARKAM" /><br/><b><code>TARKAM</code></b><br/><sub>Kamikaze Rat</sub>
</td>
<td valign="top">
<b>TAR</b> · built by <b>1</b> constructor · <em>Taros</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/tarhell.jpg" width="96" alt="Temple" title="TARHELL" /><br/><code>TARHELL</code><br/><sub>Temple</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/tarknigh.jpg" width="128" alt="Sky Knight" title="TARKNIGH" /><br/><b><code>TARKNIGH</code></b><br/><sub>Sky Knight</sub>
</td>
<td valign="top">
<b>TAR</b> · built by <b>1</b> constructor · <em>Taros</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/tarhell.jpg" width="96" alt="Temple" title="TARHELL" /><br/><code>TARHELL</code><br/><sub>Temple</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/tarlich.jpg" width="128" alt="Lich" title="TARLICH" /><br/><b><code>TARLICH</code></b><br/><sub>Lich</sub>
</td>
<td valign="top">
<b>TAR</b> · built by <b>1</b> constructor · <em>Taros</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/tarhell.jpg" width="96" alt="Temple" title="TARHELL" /><br/><code>TARHELL</code><br/><sub>Temple</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/tarmage.jpg" width="128" alt="Fire Mage" title="TARMAGE" /><br/><b><code>TARMAGE</code></b><br/><sub>Fire Mage</sub>
</td>
<td valign="top">
<b>TAR</b> · built by <b>1</b> constructor · <em>Taros</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/tarhell.jpg" width="96" alt="Temple" title="TARHELL" /><br/><code>TARHELL</code><br/><sub>Temple</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/tarmana.jpg" width="128" alt="Divine Lodestone" title="TARMANA" /><br/><b><code>TARMANA</code></b><br/><sub>Divine Lodestone</sub>
</td>
<td valign="top">
<b>TAR</b> · built by <b>1</b> constructor · <em>Taros</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/tarpries.jpg" width="96" alt="Dark Priest" title="TARPRIES" /><br/><code>TARPRIES</code><br/><sub>Dark Priest</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/tarmind.jpg" width="128" alt="Mind Mage" title="TARMIND" /><br/><b><code>TARMIND</code></b><br/><sub>Mind Mage</sub>
</td>
<td valign="top">
<b>TAR</b> · built by <b>1</b> constructor · <em>Taros</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/tarhell.jpg" width="96" alt="Temple" title="TARHELL" /><br/><code>TARHELL</code><br/><sub>Temple</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/tarngate.jpg" width="128" alt="Gate" title="TARNGATE" /><br/><b><code>TARNGATE</code></b><br/><sub>Gate</sub>
</td>
<td valign="top">
<b>TAR</b> · built by <b>1</b> constructor · <em>Taros</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/tarnecro.jpg" width="96" alt="Lokken" title="TARNECRO" /><br/><code>TARNECRO</code><br/><sub>Lokken</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/tarpries.jpg" width="128" alt="Dark Priest" title="TARPRIES" /><br/><b><code>TARPRIES</code></b><br/><sub>Dark Priest</sub>
</td>
<td valign="top">
<b>TAR</b> · built by <b>1</b> constructor · <em>Taros</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/tarhell.jpg" width="96" alt="Temple" title="TARHELL" /><br/><code>TARHELL</code><br/><sub>Temple</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/tarsh.jpg" width="128" alt="Mage Tower" title="TARSH" /><br/><b><code>TARSH</code></b><br/><sub>Mage Tower</sub>
</td>
<td valign="top">
<b>TAR</b> · built by <b>1</b> constructor · <em>Taros</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/tartb.jpg" width="96" alt="Dark Mason" title="TARTB" /><br/><code>TARTB</code><br/><sub>Dark Mason</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/tarship.jpg" width="128" alt="Ghost Ship" title="TARSHIP" /><br/><b><code>TARSHIP</code></b><br/><sub>Ghost Ship</sub>
</td>
<td valign="top">
<b>TAR</b> · built by <b>1</b> constructor · <em>Taros</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/tarcastl.jpg" width="96" alt="Cabal" title="TARCASTL" /><br/><code>TARCASTL</code><br/><sub>Cabal</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/tarspout.jpg" width="128" alt="Fire Spout" title="TARSPOUT" /><br/><b><code>TARSPOUT</code></b><br/><sub>Fire Spout</sub>
</td>
<td valign="top">
<b>TAR</b> · built by <b>1</b> constructor · <em>Taros</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/tarhell.jpg" width="96" alt="Temple" title="TARHELL" /><br/><code>TARHELL</code><br/><sub>Temple</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/tartb.jpg" width="128" alt="Dark Mason" title="TARTB" /><br/><b><code>TARTB</code></b><br/><sub>Dark Mason</sub>
</td>
<td valign="top">
<b>TAR</b> · built by <b>3</b> constructors · <em>Taros</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/tarcastl.jpg" width="96" alt="Cabal" title="TARCASTL" /><br/><code>TARCASTL</code><br/><sub>Cabal</sub></td><td valign="top" align="center" width="128"><img src="img/tak-units/tardung.jpg" width="96" alt="Abyss" title="TARDUNG" /><br/><code>TARDUNG</code><br/><sub>Abyss</sub></td><td valign="top" align="center" width="128"><img src="img/tak-units/tarhell.jpg" width="96" alt="Temple" title="TARHELL" /><br/><code>TARHELL</code><br/><sub>Temple</sub></td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/tartroop.jpg" width="128" alt="Executioner" title="TARTROOP" /><br/><b><code>TARTROOP</code></b><br/><sub>Executioner</sub>
</td>
<td valign="top">
<b>TAR</b> · built by <b>1</b> constructor · <em>Taros</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/tarcastl.jpg" width="96" alt="Cabal" title="TARCASTL" /><br/><code>TARCASTL</code><br/><sub>Cabal</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/tarwall.jpg" width="128" alt="Wall" title="TARWALL" /><br/><b><code>TARWALL</code></b><br/><sub>Wall</sub>
</td>
<td valign="top">
<b>TAR</b> · built by <b>2</b> constructors · <em>Taros</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/tarnecro.jpg" width="96" alt="Lokken" title="TARNECRO" /><br/><code>TARNECRO</code><br/><sub>Lokken</sub></td><td valign="top" align="center" width="128"><img src="img/tak-units/tartb.jpg" width="96" alt="Dark Mason" title="TARTB" /><br/><code>TARTB</code><br/><sub>Dark Mason</sub></td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/tarwitch.jpg" width="128" alt="Weather Witch" title="TARWITCH" /><br/><b><code>TARWITCH</code></b><br/><sub>Weather Witch</sub>
</td>
<td valign="top">
<b>TAR</b> · built by <b>1</b> constructor · <em>Taros</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/tardung.jpg" width="96" alt="Abyss" title="TARDUNG" /><br/><code>TARDUNG</code><br/><sub>Abyss</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/tarzom.jpg" width="128" alt="Zombie" title="TARZOM" /><br/><b><code>TARZOM</code></b><br/><sub>Zombie</sub>
</td>
<td valign="top">
<b>TAR</b> · built by <b>1</b> constructor · <em>Taros</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/tarcastl.jpg" width="96" alt="Cabal" title="TARCASTL" /><br/><code>TARCASTL</code><br/><sub>Cabal</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/tarhand.jpg" width="128" alt="Dark Hand" title="tarhand" /><br/><b><code>tarhand</code></b><br/><sub>Dark Hand</sub>
</td>
<td valign="top">
<b>TAR</b> · built by <b>1</b> constructor · <em>Taros</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/tardung.jpg" width="96" alt="Abyss" title="TARDUNG" /><br/><code>TARDUNG</code><br/><sub>Abyss</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/tarlode.jpg" width="128" alt="Lodestone" title="tarlode" /><br/><b><code>tarlode</code></b><br/><sub>Lodestone</sub>
</td>
<td valign="top">
<b>TAR</b> · built by <b>2</b> constructors · <em>Taros</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/tarnecro.jpg" width="96" alt="Lokken" title="TARNECRO" /><br/><code>TARNECRO</code><br/><sub>Lokken</sub></td><td valign="top" align="center" width="128"><img src="img/tak-units/tartb.jpg" width="96" alt="Dark Mason" title="TARTB" /><br/><code>TARTB</code><br/><sub>Dark Mason</sub></td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


### Veruna buildables — 35 units

<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/verarch.jpg" width="128" alt="Crossbowman" title="VERARCH" /><br/><b><code>VERARCH</code></b><br/><sub>Crossbowman</sub>
</td>
<td valign="top">
<b>VER</b> · built by <b>1</b> constructor · <em>Veruna</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/verkeep.jpg" width="96" alt="Enclave" title="VERKEEP" /><br/><code>VERKEEP</code><br/><sub>Enclave</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/verasy.jpg" width="128" alt="Sea Fort" title="VERASY" /><br/><b><code>VERASY</code></b><br/><sub>Sea Fort</sub>
</td>
<td valign="top">
<b>VER</b> · built by <b>3</b> constructors · <em>Veruna</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/verflag.jpg" width="96" alt="Flagship" title="VERFLAG" /><br/><code>VERFLAG</code><br/><sub>Flagship</sub></td><td valign="top" align="center" width="128"><img src="img/tak-units/verliege.jpg" width="96" alt="Priestess" title="VERLIEGE" /><br/><code>VERLIEGE</code><br/><sub>Priestess</sub></td><td valign="top" align="center" width="128"><img src="img/tak-units/vermage.jpg" width="96" alt="Kirenna" title="VERMAGE" /><br/><code>VERMAGE</code><br/><sub>Kirenna</sub></td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/verat.jpg" width="128" alt="Guard Tower" title="VERAT" /><br/><b><code>VERAT</code></b><br/><sub>Guard Tower</sub>
</td>
<td valign="top">
<b>VER</b> · built by <b>2</b> constructors · <em>Veruna</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/verliege.jpg" width="96" alt="Priestess" title="VERLIEGE" /><br/><code>VERLIEGE</code><br/><sub>Priestess</sub></td><td valign="top" align="center" width="128"><img src="img/tak-units/vermage.jpg" width="96" alt="Kirenna" title="VERMAGE" /><br/><code>VERMAGE</code><br/><sub>Kirenna</sub></td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/verbal.jpg" width="128" alt="Ballista" title="VERBAL" /><br/><b><code>VERBAL</code></b><br/><sub>Ballista</sub>
</td>
<td valign="top">
<b>VER</b> · built by <b>1</b> constructor · <em>Veruna</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/verlihr.jpg" width="96" alt="Priest of Lihr" title="VERLIHR" /><br/><code>VERLIHR</code><br/><sub>Priest of Lihr</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/verball.jpg" width="128" alt="Dirigible" title="VERBALL" /><br/><b><code>VERBALL</code></b><br/><sub>Dirigible</sub>
</td>
<td valign="top">
<b>VER</b> · built by <b>1</b> constructor · <em>Veruna</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/vercastl.jpg" width="96" alt="Citadel" title="VERCASTL" /><br/><code>VERCASTL</code><br/><sub>Citadel</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/verbers.jpg" width="128" alt="Berserker" title="VERBERS" /><br/><b><code>VERBERS</code></b><br/><sub>Berserker</sub>
</td>
<td valign="top">
<b>VER</b> · built by <b>1</b> constructor · <em>Veruna</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/vercastl.jpg" width="96" alt="Citadel" title="VERCASTL" /><br/><code>VERCASTL</code><br/><sub>Citadel</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/vercastl.jpg" width="128" alt="Citadel" title="VERCASTL" /><br/><b><code>VERCASTL</code></b><br/><sub>Citadel</sub>
</td>
<td valign="top">
<b>VER</b> · built by <b>1</b> constructor · <em>Veruna</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/verliege.jpg" width="96" alt="Priestess" title="VERLIEGE" /><br/><code>VERLIEGE</code><br/><sub>Priestess</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/vercen.jpg" width="128" alt="Centaur" title="VERCEN" /><br/><b><code>VERCEN</code></b><br/><sub>Centaur</sub>
</td>
<td valign="top">
<b>VER</b> · built by <b>1</b> constructor · <em>Veruna</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/vercastl.jpg" width="96" alt="Citadel" title="VERCASTL" /><br/><code>VERCASTL</code><br/><sub>Citadel</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/vercrus.jpg" width="128" alt="Crusader" title="VERCRUS" /><br/><b><code>VERCRUS</code></b><br/><sub>Crusader</sub>
</td>
<td valign="top">
<b>VER</b> · built by <b>1</b> constructor · <em>Veruna</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/vercastl.jpg" width="96" alt="Citadel" title="VERCASTL" /><br/><code>VERCASTL</code><br/><sub>Citadel</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/verdrag.jpg" width="128" alt="Sea Dragon" title="VERDRAG" /><br/><b><code>VERDRAG</code></b><br/><sub>Sea Dragon</sub>
</td>
<td valign="top">
<b>VER</b> · built by <b>1</b> constructor · <em>Veruna</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/verlihr.jpg" width="96" alt="Priest of Lihr" title="VERLIHR" /><br/><code>VERLIHR</code><br/><sub>Priest of Lihr</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/verflag.jpg" width="128" alt="Flagship" title="VERFLAG" /><br/><b><code>VERFLAG</code></b><br/><sub>Flagship</sub>
</td>
<td valign="top">
<b>VER</b> · built by <b>1</b> constructor · <em>Veruna</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/verasy.jpg" width="96" alt="Sea Fort" title="VERASY" /><br/><code>VERASY</code><br/><sub>Sea Fort</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/verfltwr.jpg" width="128" alt="Floating Tower" title="VERFLTWR" /><br/><b><code>VERFLTWR</code></b><br/><sub>Floating Tower</sub>
</td>
<td valign="top">
<b>VER</b> · built by <b>1</b> constructor · <em>Veruna</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/verflag.jpg" width="96" alt="Flagship" title="VERFLAG" /><br/><code>VERFLAG</code><br/><sub>Flagship</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/vergod.jpg" width="128" alt="Angel of Lihr" title="VERGOD" /><br/><b><code>VERGOD</code></b><br/><sub>Angel of Lihr</sub>
</td>
<td valign="top">
<b>VER</b> · built by <b>1</b> constructor · <em>Veruna</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/vermage.jpg" width="96" alt="Kirenna" title="VERMAGE" /><br/><code>VERMAGE</code><br/><sub>Kirenna</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/verharp.jpg" width="128" alt="Harpoon Ship" title="VERHARP" /><br/><b><code>VERHARP</code></b><br/><sub>Harpoon Ship</sub>
</td>
<td valign="top">
<b>VER</b> · built by <b>1</b> constructor · <em>Veruna</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/verasy.jpg" width="96" alt="Sea Fort" title="VERASY" /><br/><code>VERASY</code><br/><sub>Sea Fort</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/verkeep.jpg" width="128" alt="Enclave" title="VERKEEP" /><br/><b><code>VERKEEP</code></b><br/><sub>Enclave</sub>
</td>
<td valign="top">
<b>VER</b> · built by <b>3</b> constructors · <em>Veruna</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/verflag.jpg" width="96" alt="Flagship" title="VERFLAG" /><br/><code>VERFLAG</code><br/><sub>Flagship</sub></td><td valign="top" align="center" width="128"><img src="img/tak-units/verliege.jpg" width="96" alt="Priestess" title="VERLIEGE" /><br/><code>VERLIEGE</code><br/><sub>Priestess</sub></td><td valign="top" align="center" width="128"><img src="img/tak-units/vermage.jpg" width="96" alt="Kirenna" title="VERMAGE" /><br/><code>VERMAGE</code><br/><sub>Kirenna</sub></td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/verknigh.jpg" width="128" alt="Amazon Knight" title="VERKNIGH" /><br/><b><code>VERKNIGH</code></b><br/><sub>Amazon Knight</sub>
</td>
<td valign="top">
<b>VER</b> · built by <b>1</b> constructor · <em>Veruna</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/vercastl.jpg" width="96" alt="Citadel" title="VERCASTL" /><br/><code>VERCASTL</code><br/><sub>Citadel</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/verliege.jpg" width="128" alt="Priestess" title="VERLIEGE" /><br/><b><code>VERLIEGE</code></b><br/><sub>Priestess</sub>
</td>
<td valign="top">
<b>VER</b> · built by <b>2</b> constructors · <em>Veruna</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/vercastl.jpg" width="96" alt="Citadel" title="VERCASTL" /><br/><code>VERCASTL</code><br/><sub>Citadel</sub></td><td valign="top" align="center" width="128"><img src="img/tak-units/verkeep.jpg" width="96" alt="Enclave" title="VERKEEP" /><br/><code>VERKEEP</code><br/><sub>Enclave</sub></td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/verlight.jpg" width="128" alt="Lighthouse" title="VERLIGHT" /><br/><b><code>VERLIGHT</code></b><br/><sub>Lighthouse</sub>
</td>
<td valign="top">
<b>VER</b> · built by <b>1</b> constructor · <em>Veruna</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/verliege.jpg" width="96" alt="Priestess" title="VERLIEGE" /><br/><code>VERLIEGE</code><br/><sub>Priestess</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/verlihr.jpg" width="128" alt="Priest of Lihr" title="VERLIHR" /><br/><b><code>VERLIHR</code></b><br/><sub>Priest of Lihr</sub>
</td>
<td valign="top">
<b>VER</b> · built by <b>1</b> constructor · <em>Veruna</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/vercastl.jpg" width="96" alt="Citadel" title="VERCASTL" /><br/><code>VERCASTL</code><br/><sub>Citadel</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/verman.jpg" width="128" alt="Man of War" title="VERMAN" /><br/><b><code>VERMAN</code></b><br/><sub>Man of War</sub>
</td>
<td valign="top">
<b>VER</b> · built by <b>1</b> constructor · <em>Veruna</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/verasy.jpg" width="96" alt="Sea Fort" title="VERASY" /><br/><code>VERASY</code><br/><sub>Sea Fort</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/vermana.jpg" width="128" alt="Divine Lodestone" title="VERMANA" /><br/><b><code>VERMANA</code></b><br/><sub>Divine Lodestone</sub>
</td>
<td valign="top">
<b>VER</b> · built by <b>1</b> constructor · <em>Veruna</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/verlihr.jpg" width="96" alt="Priest of Lihr" title="VERLIHR" /><br/><code>VERLIHR</code><br/><sub>Priest of Lihr</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/vermer.jpg" width="128" alt="Mer Warrior" title="VERMER" /><br/><b><code>VERMER</code></b><br/><sub>Mer Warrior</sub>
</td>
<td valign="top">
<b>VER</b> · built by <b>1</b> constructor · <em>Veruna</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/verkeep.jpg" width="96" alt="Enclave" title="VERKEEP" /><br/><code>VERKEEP</code><br/><sub>Enclave</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/vermort.jpg" width="128" alt="Mortar" title="VERMORT" /><br/><b><code>VERMORT</code></b><br/><sub>Mortar</sub>
</td>
<td valign="top">
<b>VER</b> · built by <b>1</b> constructor · <em>Veruna</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/verliege.jpg" width="96" alt="Priestess" title="VERLIEGE" /><br/><code>VERLIEGE</code><br/><sub>Priestess</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/vermusk.jpg" width="128" alt="Musketeer" title="VERMUSK" /><br/><b><code>VERMUSK</code></b><br/><sub>Musketeer</sub>
</td>
<td valign="top">
<b>VER</b> · built by <b>1</b> constructor · <em>Veruna</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/vercastl.jpg" width="96" alt="Citadel" title="VERCASTL" /><br/><code>VERCASTL</code><br/><sub>Citadel</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/verngate.jpg" width="128" alt="Gate" title="VERNGATE" /><br/><b><code>VERNGATE</code></b><br/><sub>Gate</sub>
</td>
<td valign="top">
<b>VER</b> · built by <b>1</b> constructor · <em>Veruna</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/vermage.jpg" width="96" alt="Kirenna" title="VERMAGE" /><br/><code>VERMAGE</code><br/><sub>Kirenna</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/verpult.jpg" width="128" alt="Catapult" title="VERPULT" /><br/><b><code>VERPULT</code></b><br/><sub>Catapult</sub>
</td>
<td valign="top">
<b>VER</b> · built by <b>1</b> constructor · <em>Veruna</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/verkeep.jpg" width="96" alt="Enclave" title="VERKEEP" /><br/><code>VERKEEP</code><br/><sub>Enclave</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/verscout.jpg" width="128" alt="Skiff" title="VERSCOUT" /><br/><b><code>VERSCOUT</code></b><br/><sub>Skiff</sub>
</td>
<td valign="top">
<b>VER</b> · built by <b>1</b> constructor · <em>Veruna</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/verasy.jpg" width="96" alt="Sea Fort" title="VERASY" /><br/><code>VERASY</code><br/><sub>Sea Fort</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/versword.jpg" width="128" alt="Warrior" title="VERSWORD" /><br/><b><code>VERSWORD</code></b><br/><sub>Warrior</sub>
</td>
<td valign="top">
<b>VER</b> · built by <b>1</b> constructor · <em>Veruna</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/verkeep.jpg" width="96" alt="Enclave" title="VERKEEP" /><br/><code>VERKEEP</code><br/><sub>Enclave</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/vertower.jpg" width="128" alt="Bastion" title="VERTOWER" /><br/><b><code>VERTOWER</code></b><br/><sub>Bastion</sub>
</td>
<td valign="top">
<b>VER</b> · built by <b>1</b> constructor · <em>Veruna</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/verliege.jpg" width="96" alt="Priestess" title="VERLIEGE" /><br/><code>VERLIEGE</code><br/><sub>Priestess</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/vertrans.jpg" width="128" alt="Transport Ship" title="VERTRANS" /><br/><b><code>VERTRANS</code></b><br/><sub>Transport Ship</sub>
</td>
<td valign="top">
<b>VER</b> · built by <b>1</b> constructor · <em>Veruna</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/verasy.jpg" width="96" alt="Sea Fort" title="VERASY" /><br/><code>VERASY</code><br/><sub>Sea Fort</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/vertre.jpg" width="128" alt="Trebuchet Ship" title="VERTRE" /><br/><b><code>VERTRE</code></b><br/><sub>Trebuchet Ship</sub>
</td>
<td valign="top">
<b>VER</b> · built by <b>1</b> constructor · <em>Veruna</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/verasy.jpg" width="96" alt="Sea Fort" title="VERASY" /><br/><code>VERASY</code><br/><sub>Sea Fort</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/verwall.jpg" width="128" alt="Wall" title="VERWALL" /><br/><b><code>VERWALL</code></b><br/><sub>Wall</sub>
</td>
<td valign="top">
<b>VER</b> · built by <b>2</b> constructors · <em>Veruna</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/verliege.jpg" width="96" alt="Priestess" title="VERLIEGE" /><br/><code>VERLIEGE</code><br/><sub>Priestess</sub></td><td valign="top" align="center" width="128"><img src="img/tak-units/vermage.jpg" width="96" alt="Kirenna" title="VERMAGE" /><br/><code>VERMAGE</code><br/><sub>Kirenna</sub></td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/verlode.jpg" width="128" alt="Lodestone" title="verlode" /><br/><b><code>verlode</code></b><br/><sub>Lodestone</sub>
</td>
<td valign="top">
<b>VER</b> · built by <b>3</b> constructors · <em>Veruna</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/verflag.jpg" width="96" alt="Flagship" title="VERFLAG" /><br/><code>VERFLAG</code><br/><sub>Flagship</sub></td><td valign="top" align="center" width="128"><img src="img/tak-units/verliege.jpg" width="96" alt="Priestess" title="VERLIEGE" /><br/><code>VERLIEGE</code><br/><sub>Priestess</sub></td><td valign="top" align="center" width="128"><img src="img/tak-units/vermage.jpg" width="96" alt="Kirenna" title="VERMAGE" /><br/><code>VERMAGE</code><br/><sub>Kirenna</sub></td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/verpar.jpg" width="128" alt="Parrot" title="verpar" /><br/><b><code>verpar</code></b><br/><sub>Parrot</sub>
</td>
<td valign="top">
<b>VER</b> · built by <b>1</b> constructor · <em>Veruna</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/verkeep.jpg" width="96" alt="Enclave" title="VERKEEP" /><br/><code>VERKEEP</code><br/><sub>Enclave</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/verpill.jpg" width="128" alt="Pillar of Light" title="verpill" /><br/><b><code>verpill</code></b><br/><sub>Pillar of Light</sub>
</td>
<td valign="top">
<b>VER</b> · built by <b>1</b> constructor · <em>Veruna</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/verlihr.jpg" width="96" alt="Priest of Lihr" title="VERLIHR" /><br/><code>VERLIHR</code><br/><sub>Priest of Lihr</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


### Zhon buildables — 27 units

<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/zonamoe.jpg" width="128" alt="Giant Orm" title="ZONAMOE" /><br/><b><code>ZONAMOE</code></b><br/><sub>Giant Orm</sub>
</td>
<td valign="top">
<b>ZON</b> · built by <b>1</b> constructor · <em>Zhon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/zonsham.jpg" width="96" alt="Shaman" title="ZONSHAM" /><br/><code>ZONSHAM</code><br/><sub>Shaman</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/zonbar.jpg" width="128" alt="Giant Barracuda" title="ZONBAR" /><br/><b><code>ZONBAR</code></b><br/><sub>Giant Barracuda</sub>
</td>
<td valign="top">
<b>ZON</b> · built by <b>1</b> constructor · <em>Zhon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/zonsham.jpg" width="96" alt="Shaman" title="ZONSHAM" /><br/><code>ZONSHAM</code><br/><sub>Shaman</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/zonbasil.jpg" width="128" alt="Basilisk" title="ZONBASIL" /><br/><b><code>ZONBASIL</code></b><br/><sub>Basilisk</sub>
</td>
<td valign="top">
<b>ZON</b> · built by <b>1</b> constructor · <em>Zhon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/zontrain.jpg" width="96" alt="Beast Tamer" title="ZONTRAIN" /><br/><code>ZONTRAIN</code><br/><sub>Beast Tamer</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/zonbat.jpg" width="128" alt="Bat" title="ZONBAT" /><br/><b><code>ZONBAT</code></b><br/><sub>Bat</sub>
</td>
<td valign="top">
<b>ZON</b> · built by <b>1</b> constructor · <em>Zhon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/zonhand.jpg" width="96" alt="Beast Handler" title="ZONHAND" /><br/><code>ZONHAND</code><br/><sub>Beast Handler</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/zondrag.jpg" width="128" alt="Ancient Dragon" title="ZONDRAG" /><br/><b><code>ZONDRAG</code></b><br/><sub>Ancient Dragon</sub>
</td>
<td valign="top">
<b>ZON</b> · built by <b>1</b> constructor · <em>Zhon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/zonsham.jpg" width="96" alt="Shaman" title="ZONSHAM" /><br/><code>ZONSHAM</code><br/><sub>Shaman</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/zondrake.jpg" width="128" alt="Drake" title="ZONDRAKE" /><br/><b><code>ZONDRAKE</code></b><br/><sub>Drake</sub>
</td>
<td valign="top">
<b>ZON</b> · built by <b>1</b> constructor · <em>Zhon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/zonlord.jpg" width="96" alt="Beast Lord" title="ZONLORD" /><br/><code>ZONLORD</code><br/><sub>Beast Lord</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/zonflies.jpg" width="128" alt="Wisp" title="ZONFLIES" /><br/><b><code>ZONFLIES</code></b><br/><sub>Wisp</sub>
</td>
<td valign="top">
<b>ZON</b> · built by <b>1</b> constructor · <em>Zhon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/zonlord.jpg" width="96" alt="Beast Lord" title="ZONLORD" /><br/><code>ZONLORD</code><br/><sub>Beast Lord</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/zongiant.jpg" width="128" alt="Stone Giant" title="ZONGIANT" /><br/><b><code>ZONGIANT</code></b><br/><sub>Stone Giant</sub>
</td>
<td valign="top">
<b>ZON</b> · built by <b>1</b> constructor · <em>Zhon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/zonlord.jpg" width="96" alt="Beast Lord" title="ZONLORD" /><br/><code>ZONLORD</code><br/><sub>Beast Lord</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/zonglyph.jpg" width="128" alt="Death Totem" title="ZONGLYPH" /><br/><b><code>ZONGLYPH</code></b><br/><sub>Death Totem</sub>
</td>
<td valign="top">
<b>ZON</b> · built by <b>3</b> constructors · <em>Zhon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/zonhunt.jpg" width="96" alt="Thirsha" title="ZONHUNT" /><br/><code>ZONHUNT</code><br/><sub>Thirsha</sub></td><td valign="top" align="center" width="128">—<br/><code>ZONHURT</code><br/><sub>Injured Thirsha</sub></td><td valign="top" align="center" width="128"><img src="img/tak-units/zontrain.jpg" width="96" alt="Beast Tamer" title="ZONTRAIN" /><br/><code>ZONTRAIN</code><br/><sub>Beast Tamer</sub></td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/zongob.jpg" width="128" alt="Goblin" title="ZONGOB" /><br/><b><code>ZONGOB</code></b><br/><sub>Goblin</sub>
</td>
<td valign="top">
<b>ZON</b> · built by <b>1</b> constructor · <em>Zhon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/zonhand.jpg" width="96" alt="Beast Handler" title="ZONHAND" /><br/><code>ZONHAND</code><br/><sub>Beast Handler</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/zongod.jpg" width="128" alt="Wrath of Tammuz" title="ZONGOD" /><br/><b><code>ZONGOD</code></b><br/><sub>Wrath of Tammuz</sub>
</td>
<td valign="top">
<b>ZON</b> · built by <b>1</b> constructor · <em>Zhon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/zonhunt.jpg" width="96" alt="Thirsha" title="ZONHUNT" /><br/><code>ZONHUNT</code><br/><sub>Thirsha</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/zongryp.jpg" width="128" alt="Gryphon" title="ZONGRYP" /><br/><b><code>ZONGRYP</code></b><br/><sub>Gryphon</sub>
</td>
<td valign="top">
<b>ZON</b> · built by <b>1</b> constructor · <em>Zhon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/zontrain.jpg" width="96" alt="Beast Tamer" title="ZONTRAIN" /><br/><code>ZONTRAIN</code><br/><sub>Beast Tamer</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/zonhand.jpg" width="128" alt="Beast Handler" title="ZONHAND" /><br/><b><code>ZONHAND</code></b><br/><sub>Beast Handler</sub>
</td>
<td valign="top">
<b>ZON</b> · built by <b>3</b> constructors · <em>Zhon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/zonhunt.jpg" width="96" alt="Thirsha" title="ZONHUNT" /><br/><code>ZONHUNT</code><br/><sub>Thirsha</sub></td><td valign="top" align="center" width="128">—<br/><code>ZONHURT</code><br/><sub>Injured Thirsha</sub></td><td valign="top" align="center" width="128"><img src="img/tak-units/zontrain.jpg" width="96" alt="Beast Tamer" title="ZONTRAIN" /><br/><code>ZONTRAIN</code><br/><sub>Beast Tamer</sub></td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/zonharp.jpg" width="128" alt="Harpy" title="ZONHARP" /><br/><b><code>ZONHARP</code></b><br/><sub>Harpy</sub>
</td>
<td valign="top">
<b>ZON</b> · built by <b>1</b> constructor · <em>Zhon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/zontrain.jpg" width="96" alt="Beast Tamer" title="ZONTRAIN" /><br/><code>ZONTRAIN</code><br/><sub>Beast Tamer</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/zonkrak.jpg" width="128" alt="Kraken" title="ZONKRAK" /><br/><b><code>ZONKRAK</code></b><br/><sub>Kraken</sub>
</td>
<td valign="top">
<b>ZON</b> · built by <b>1</b> constructor · <em>Zhon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/zontrain.jpg" width="96" alt="Beast Tamer" title="ZONTRAIN" /><br/><code>ZONTRAIN</code><br/><sub>Beast Tamer</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/zonlord.jpg" width="128" alt="Beast Lord" title="ZONLORD" /><br/><b><code>ZONLORD</code></b><br/><sub>Beast Lord</sub>
</td>
<td valign="top">
<b>ZON</b> · built by <b>1</b> constructor · <em>Zhon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/zontrain.jpg" width="96" alt="Beast Tamer" title="ZONTRAIN" /><br/><code>ZONTRAIN</code><br/><sub>Beast Tamer</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/zonmana.jpg" width="128" alt="Divine Lodestone" title="ZONMANA" /><br/><b><code>ZONMANA</code></b><br/><sub>Divine Lodestone</sub>
</td>
<td valign="top">
<b>ZON</b> · built by <b>1</b> constructor · <em>Zhon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/zonsham.jpg" width="96" alt="Shaman" title="ZONSHAM" /><br/><code>ZONSHAM</code><br/><sub>Shaman</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/zonorc.jpg" width="128" alt="Jungle Orc" title="ZONORC" /><br/><b><code>ZONORC</code></b><br/><sub>Jungle Orc</sub>
</td>
<td valign="top">
<b>ZON</b> · built by <b>1</b> constructor · <em>Zhon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/zonlord.jpg" width="96" alt="Beast Lord" title="ZONLORD" /><br/><code>ZONLORD</code><br/><sub>Beast Lord</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/zonroc.jpg" width="128" alt="Roc" title="ZONROC" /><br/><b><code>ZONROC</code></b><br/><sub>Roc</sub>
</td>
<td valign="top">
<b>ZON</b> · built by <b>1</b> constructor · <em>Zhon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/zonlord.jpg" width="96" alt="Beast Lord" title="ZONLORD" /><br/><code>ZONLORD</code><br/><sub>Beast Lord</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/zonsham.jpg" width="128" alt="Shaman" title="ZONSHAM" /><br/><b><code>ZONSHAM</code></b><br/><sub>Shaman</sub>
</td>
<td valign="top">
<b>ZON</b> · built by <b>1</b> constructor · <em>Zhon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/zonlord.jpg" width="96" alt="Beast Lord" title="ZONLORD" /><br/><code>ZONLORD</code><br/><sub>Beast Lord</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/zonswamp.jpg" width="128" alt="Swamp Beast" title="ZONSWAMP" /><br/><b><code>ZONSWAMP</code></b><br/><sub>Swamp Beast</sub>
</td>
<td valign="top">
<b>ZON</b> · built by <b>1</b> constructor · <em>Zhon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/zonhand.jpg" width="96" alt="Beast Handler" title="ZONHAND" /><br/><code>ZONHAND</code><br/><sub>Beast Handler</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/zontrain.jpg" width="128" alt="Beast Tamer" title="ZONTRAIN" /><br/><b><code>ZONTRAIN</code></b><br/><sub>Beast Tamer</sub>
</td>
<td valign="top">
<b>ZON</b> · built by <b>2</b> constructors · <em>Zhon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/zonhand.jpg" width="96" alt="Beast Handler" title="ZONHAND" /><br/><code>ZONHAND</code><br/><sub>Beast Handler</sub></td><td valign="top" align="center" width="128"><img src="img/tak-units/zonlord.jpg" width="96" alt="Beast Lord" title="ZONLORD" /><br/><code>ZONLORD</code><br/><sub>Beast Lord</sub></td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/zontroll.jpg" width="128" alt="Troll" title="ZONTROLL" /><br/><b><code>ZONTROLL</code></b><br/><sub>Troll</sub>
</td>
<td valign="top">
<b>ZON</b> · built by <b>1</b> constructor · <em>Zhon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/zonhand.jpg" width="96" alt="Beast Handler" title="ZONHAND" /><br/><code>ZONHAND</code><br/><sub>Beast Handler</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/zonwolf.jpg" width="128" alt="Spirit Wolf" title="ZONWOLF" /><br/><b><code>ZONWOLF</code></b><br/><sub>Spirit Wolf</sub>
</td>
<td valign="top">
<b>ZON</b> · built by <b>1</b> constructor · <em>Zhon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/zontrain.jpg" width="96" alt="Beast Tamer" title="ZONTRAIN" /><br/><code>ZONTRAIN</code><br/><sub>Beast Tamer</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/zonfire.jpg" width="128" alt="Sacred Fire" title="zonfire" /><br/><b><code>zonfire</code></b><br/><sub>Sacred Fire</sub>
</td>
<td valign="top">
<b>ZON</b> · built by <b>3</b> constructors · <em>Zhon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/zonhand.jpg" width="96" alt="Beast Handler" title="ZONHAND" /><br/><code>ZONHAND</code><br/><sub>Beast Handler</sub></td><td valign="top" align="center" width="128"><img src="img/tak-units/zonhunt.jpg" width="96" alt="Thirsha" title="ZONHUNT" /><br/><code>ZONHUNT</code><br/><sub>Thirsha</sub></td><td valign="top" align="center" width="128">—<br/><code>ZONHURT</code><br/><sub>Injured Thirsha</sub></td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/zonlode.jpg" width="128" alt="Lodestone" title="zonlode" /><br/><b><code>zonlode</code></b><br/><sub>Lodestone</sub>
</td>
<td valign="top">
<b>ZON</b> · built by <b>5</b> constructors · <em>Zhon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/zonhand.jpg" width="96" alt="Beast Handler" title="ZONHAND" /><br/><code>ZONHAND</code><br/><sub>Beast Handler</sub></td><td valign="top" align="center" width="128"><img src="img/tak-units/zonhunt.jpg" width="96" alt="Thirsha" title="ZONHUNT" /><br/><code>ZONHUNT</code><br/><sub>Thirsha</sub></td><td valign="top" align="center" width="128">—<br/><code>ZONHURT</code><br/><sub>Injured Thirsha</sub></td><td valign="top" align="center" width="128"><img src="img/tak-units/zonlord.jpg" width="96" alt="Beast Lord" title="ZONLORD" /><br/><code>ZONLORD</code><br/><sub>Beast Lord</sub></td></tr>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/zontrain.jpg" width="96" alt="Beast Tamer" title="ZONTRAIN" /><br/><code>ZONTRAIN</code><br/><sub>Beast Tamer</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/zonter.jpg" width="128" alt="Hunter" title="zonter" /><br/><b><code>zonter</code></b><br/><sub>Hunter</sub>
</td>
<td valign="top">
<b>ZON</b> · built by <b>1</b> constructor · <em>Zhon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/zonhand.jpg" width="96" alt="Beast Handler" title="ZONHAND" /><br/><code>ZONHAND</code><br/><sub>Beast Handler</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


### Creon buildables — 24 units

<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/creacad.jpg" width="128" alt="Academy" title="CREACAD" /><br/><b><code>CREACAD</code></b><br/><sub>Academy</sub>
</td>
<td valign="top">
<b>CRE</b> · built by <b>2</b> constructors · <em>Creon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/crechie.jpg" width="96" alt="Chief Engineer" title="CRECHIE" /><br/><code>CRECHIE</code><br/><sub>Chief Engineer</sub></td><td valign="top" align="center" width="128"><img src="img/tak-units/cremech.jpg" width="96" alt="Mechanic" title="CREMECH" /><br/><code>CREMECH</code><br/><sub>Mechanic</sub></td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/creaeri.jpg" width="128" alt="Aerial Juggernaut" title="CREAERI" /><br/><b><code>CREAERI</code></b><br/><sub>Aerial Juggernaut</sub>
</td>
<td valign="top">
<b>CRE</b> · built by <b>1</b> constructor · <em>Creon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/crechie.jpg" width="96" alt="Chief Engineer" title="CRECHIE" /><br/><code>CRECHIE</code><br/><sub>Chief Engineer</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/creauto.jpg" width="128" alt="Automaton" title="CREAUTO" /><br/><b><code>CREAUTO</code></b><br/><sub>Automaton</sub>
</td>
<td valign="top">
<b>CRE</b> · built by <b>1</b> constructor · <em>Creon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/cresmit.jpg" width="96" alt="Smithy" title="CRESMIT" /><br/><code>CRESMIT</code><br/><sub>Smithy</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/crebarn.jpg" width="128" alt="Barnstormer" title="CREBARN" /><br/><b><code>CREBARN</code></b><br/><sub>Barnstormer</sub>
</td>
<td valign="top">
<b>CRE</b> · built by <b>1</b> constructor · <em>Creon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/cresmit.jpg" width="96" alt="Smithy" title="CRESMIT" /><br/><code>CRESMIT</code><br/><sub>Smithy</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/crebeas.jpg" width="128" alt="Beast Rider" title="CREBEAS" /><br/><b><code>CREBEAS</code></b><br/><sub>Beast Rider</sub>
</td>
<td valign="top">
<b>CRE</b> · built by <b>1</b> constructor · <em>Creon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/creacad.jpg" width="96" alt="Academy" title="CREACAD" /><br/><code>CREACAD</code><br/><sub>Academy</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/crebomb.jpg" width="128" alt="Bomb Sprinkler" title="CREBOMB" /><br/><b><code>CREBOMB</code></b><br/><sub>Bomb Sprinkler</sub>
</td>
<td valign="top">
<b>CRE</b> · built by <b>1</b> constructor · <em>Creon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/cremech.jpg" width="96" alt="Mechanic" title="CREMECH" /><br/><code>CREMECH</code><br/><sub>Mechanic</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/crechie.jpg" width="128" alt="Chief Engineer" title="CRECHIE" /><br/><b><code>CRECHIE</code></b><br/><sub>Chief Engineer</sub>
</td>
<td valign="top">
<b>CRE</b> · built by <b>1</b> constructor · <em>Creon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/creacad.jpg" width="96" alt="Academy" title="CREACAD" /><br/><code>CREACAD</code><br/><sub>Academy</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/credrag.jpg" width="128" alt="Neo Dragon" title="CREDRAG" /><br/><b><code>CREDRAG</code></b><br/><sub>Neo Dragon</sub>
</td>
<td valign="top">
<b>CRE</b> · built by <b>1</b> constructor · <em>Creon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/creacad.jpg" width="96" alt="Academy" title="CREACAD" /><br/><code>CREACAD</code><br/><sub>Academy</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/crefire.jpg" width="128" alt="Fire Wagon" title="CREFIRE" /><br/><b><code>CREFIRE</code></b><br/><sub>Fire Wagon</sub>
</td>
<td valign="top">
<b>CRE</b> · built by <b>1</b> constructor · <em>Creon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/cresmit.jpg" width="96" alt="Smithy" title="CRESMIT" /><br/><code>CRESMIT</code><br/><sub>Smithy</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/cregate.jpg" width="128" alt="Gate" title="CREGATE" /><br/><b><code>CREGATE</code></b><br/><sub>Gate</sub>
</td>
<td valign="top">
<b>CRE</b> · built by <b>1</b> constructor · <em>Creon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/cresage.jpg" width="96" alt="Sage" title="CRESAGE" /><br/><code>CRESAGE</code><br/><sub>Sage</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/cregatl.jpg" width="128" alt="Gatling Crossbow" title="CREGATL" /><br/><b><code>CREGATL</code></b><br/><sub>Gatling Crossbow</sub>
</td>
<td valign="top">
<b>CRE</b> · built by <b>2</b> constructors · <em>Creon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/cremech.jpg" width="96" alt="Mechanic" title="CREMECH" /><br/><code>CREMECH</code><br/><sub>Mechanic</sub></td><td valign="top" align="center" width="128"><img src="img/tak-units/cresage.jpg" width="96" alt="Sage" title="CRESAGE" /><br/><code>CRESAGE</code><br/><sub>Sage</sub></td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/cregod.jpg" width="128" alt="Ghost of Garacaius" title="CREGOD" /><br/><b><code>CREGOD</code></b><br/><sub>Ghost of Garacaius</sub>
</td>
<td valign="top">
<b>CRE</b> · built by <b>1</b> constructor · <em>Creon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/cresage.jpg" width="96" alt="Sage" title="CRESAGE" /><br/><code>CRESAGE</code><br/><sub>Sage</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/creiron.jpg" width="128" alt="Iron Clad" title="CREIRON" /><br/><b><code>CREIRON</code></b><br/><sub>Iron Clad</sub>
</td>
<td valign="top">
<b>CRE</b> · built by <b>1</b> constructor · <em>Creon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/crenavy.jpg" width="96" alt="Navy Yard" title="CRENAVY" /><br/><code>CRENAVY</code><br/><sub>Navy Yard</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/crelode.jpg" width="128" alt="Mana Refinery" title="CRELODE" /><br/><b><code>CRELODE</code></b><br/><sub>Mana Refinery</sub>
</td>
<td valign="top">
<b>CRE</b> · built by <b>2</b> constructors · <em>Creon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/cremech.jpg" width="96" alt="Mechanic" title="CREMECH" /><br/><code>CREMECH</code><br/><sub>Mechanic</sub></td><td valign="top" align="center" width="128"><img src="img/tak-units/cresage.jpg" width="96" alt="Sage" title="CRESAGE" /><br/><code>CRESAGE</code><br/><sub>Sage</sub></td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/cremana.jpg" width="128" alt="Mana Amplifier" title="CREMANA" /><br/><b><code>CREMANA</code></b><br/><sub>Mana Amplifier</sub>
</td>
<td valign="top">
<b>CRE</b> · built by <b>1</b> constructor · <em>Creon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/crechie.jpg" width="96" alt="Chief Engineer" title="CRECHIE" /><br/><code>CRECHIE</code><br/><sub>Chief Engineer</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/cremech.jpg" width="128" alt="Mechanic" title="CREMECH" /><br/><b><code>CREMECH</code></b><br/><sub>Mechanic</sub>
</td>
<td valign="top">
<b>CRE</b> · built by <b>1</b> constructor · <em>Creon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/cresmit.jpg" width="96" alt="Smithy" title="CRESMIT" /><br/><code>CRESMIT</code><br/><sub>Smithy</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/crenavy.jpg" width="128" alt="Navy Yard" title="CRENAVY" /><br/><b><code>CRENAVY</code></b><br/><sub>Navy Yard</sub>
</td>
<td valign="top">
<b>CRE</b> · built by <b>2</b> constructors · <em>Creon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/cremech.jpg" width="96" alt="Mechanic" title="CREMECH" /><br/><code>CREMECH</code><br/><sub>Mechanic</sub></td><td valign="top" align="center" width="128"><img src="img/tak-units/cresage.jpg" width="96" alt="Sage" title="CRESAGE" /><br/><code>CRESAGE</code><br/><sub>Sage</sub></td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/crepris.jpg" width="128" alt="Prismatic Mirror" title="CREPRIS" /><br/><b><code>CREPRIS</code></b><br/><sub>Prismatic Mirror</sub>
</td>
<td valign="top">
<b>CRE</b> · built by <b>1</b> constructor · <em>Creon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/cremech.jpg" width="96" alt="Mechanic" title="CREMECH" /><br/><code>CREMECH</code><br/><sub>Mechanic</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/creshoc.jpg" width="128" alt="Shock Trooper" title="CRESHOC" /><br/><b><code>CRESHOC</code></b><br/><sub>Shock Trooper</sub>
</td>
<td valign="top">
<b>CRE</b> · built by <b>1</b> constructor · <em>Creon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/creacad.jpg" width="96" alt="Academy" title="CREACAD" /><br/><code>CREACAD</code><br/><sub>Academy</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/cresmit.jpg" width="128" alt="Smithy" title="CRESMIT" /><br/><b><code>CRESMIT</code></b><br/><sub>Smithy</sub>
</td>
<td valign="top">
<b>CRE</b> · built by <b>3</b> constructors · <em>Creon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/crechie.jpg" width="96" alt="Chief Engineer" title="CRECHIE" /><br/><code>CRECHIE</code><br/><sub>Chief Engineer</sub></td><td valign="top" align="center" width="128"><img src="img/tak-units/cremech.jpg" width="96" alt="Mechanic" title="CREMECH" /><br/><code>CREMECH</code><br/><sub>Mechanic</sub></td><td valign="top" align="center" width="128"><img src="img/tak-units/cresage.jpg" width="96" alt="Sage" title="CRESAGE" /><br/><code>CRESAGE</code><br/><sub>Sage</sub></td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/crester.jpg" width="128" alt="Stern Wheeler" title="CRESTER" /><br/><b><code>CRESTER</code></b><br/><sub>Stern Wheeler</sub>
</td>
<td valign="top">
<b>CRE</b> · built by <b>1</b> constructor · <em>Creon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/crenavy.jpg" width="96" alt="Navy Yard" title="CRENAVY" /><br/><code>CRENAVY</code><br/><sub>Navy Yard</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/cresubm.jpg" width="128" alt="Submersible" title="CRESUBM" /><br/><b><code>CRESUBM</code></b><br/><sub>Submersible</sub>
</td>
<td valign="top">
<b>CRE</b> · built by <b>1</b> constructor · <em>Creon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/crenavy.jpg" width="96" alt="Navy Yard" title="CRENAVY" /><br/><code>CRENAVY</code><br/><sub>Navy Yard</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/cretort.jpg" width="128" alt="Tortoise" title="CRETORT" /><br/><b><code>CRETORT</code></b><br/><sub>Tortoise</sub>
</td>
<td valign="top">
<b>CRE</b> · built by <b>1</b> constructor · <em>Creon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/cresmit.jpg" width="96" alt="Smithy" title="CRESMIT" /><br/><code>CRESMIT</code><br/><sub>Smithy</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/crewall.jpg" width="128" alt="Wall" title="CREWALL" /><br/><b><code>CREWALL</code></b><br/><sub>Wall</sub>
</td>
<td valign="top">
<b>CRE</b> · built by <b>2</b> constructors · <em>Creon</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/cremech.jpg" width="96" alt="Mechanic" title="CREMECH" /><br/><code>CREMECH</code><br/><sub>Mechanic</sub></td><td valign="top" align="center" width="128"><img src="img/tak-units/cresage.jpg" width="96" alt="Sage" title="CRESAGE" /><br/><code>CRESAGE</code><br/><sub>Sage</sub></td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>


### NPCs buildables — 1 unit

<table>
<tr><td valign="top" width="160" rowspan="2" align="center">
<img src="img/tak-units/npctemp.jpg" width="128" alt="Temple of Belial" title="NPCTEMP" /><br/><b><code>NPCTEMP</code></b><br/><sub>Temple of Belial</sub>
</td>
<td valign="top">
<b>NPC</b> · built by <b>1</b> constructor · <em>NPC</em>
</td></tr>
<tr><td valign="top">
<table>
<tr><td valign="top" align="center" width="128"><img src="img/tak-units/tarprie2.jpg" width="96" alt="Darkest Priest" title="TARPRIE2" /><br/><code>TARPRIE2</code><br/><sub>Darkest Priest</sub></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>
</td></tr>
</table>




### Units not registered with any builder

55 units defined in `units/*.fbi` but not reachable
through any constructor's canbuild list. These are mission-only
spawns, monsters, wildlife, decoy units, or unused content. Full
stats remain in [tak-units.md](tak-units.md).

`ARAKING`, `ARANULL`, `ARAPRIE2`, `CRESAGE`, `LIFBIRD`, `LIFCOW`, `LIFDEER`, `LIFDEER2`, `LIFSABER`, `LIFWOLF`, `MONBOAR`, `MONDEV`, `MONELEM`, `MONGHOUL`, `MONMUM`, `MONPIRAN`, `NPCALCH`, `NPCAYLA`, `NPCBEG`, `NPCBEG2`, `NPCBOTL`, `NPCBURI`, `NPCDERN`, `NPCDUMA`, `NPCEMEN`, `NPCFARM`, `NPCFARM2`, `NPCFLAG`, `NPCHEKET`, `NPCHUNT`, `NPCJOR`, `NPCJOR2`, `NPCLEIM`, `NPCPEAS`, `NPCPEAS2`, `NPCPOW1`, `NPCPOW2`, `NPCREF`, `NPCRIXX`, `NPCSAIL`, `NPCSHOP`, `NPCTEMP2`, `NPCTHESH`, `NPCTRIBE`, `NPCWAGON`, `TARCSHIP`, `TARHEL`, `TARNECR2`, `TARNECRO`, `TARPRIE2`, `VERMAGE`, `ZONHUNT`, `ZONHURT`, `ZONSPIDE`, `ZONWOLF2`.



