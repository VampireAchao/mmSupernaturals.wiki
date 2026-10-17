# Features

This page first explains three concepts that run through the whole plugin, then gives the complete ability tables for the nine identities, and finally covers the systems they share.

> Every number below is the **default in the `config.yml` written on the first 1.5.0 start**. Key names are included so you can look them up directly in **[Configuration](Configuration)**.

---

## 1. Three basic concepts

### Race / Type

Each player has a `superType` in `data.yml`, one of:

```
human · vampire · ghoul · werewolf · demon · priest · witchhunter · angel · enderborn
```

`SuperNPlayer.isSuper()` excludes four of them from “supernatural”:

| Counted as supernatural (`isSuper() == true`) | Counted as the “human side” (`isSuper() == false`) |
|---|---|
| vampire, ghoul, werewolf, demon, enderborn | **human, priest, witchhunter, angel** |

That line decides a lot of rules:

- A priest’s Banish, Exorcise and Drain **only work on the supernatural**; they do nothing to priests, witch hunters or angels.
- An angel’s Purify (paper) also requires a supernatural target, so **an angel cannot purify an angel**.
- A vampire, ghoul or werewolf only spreads its curse when it kills someone on the **human side**.
- Witch hunter bounties only pick the supernatural.
- The church altar’s holy light only kills the supernatural, not priests, witch hunters or angels.

### Power

- The range is **0 – 10,000**, enforced by `SuperNPlayer.setPower()`; hand-edited saves are clamped too (since 1.5.0).
- Everything that scales with power uses the same formula:

```
effective bonus = configured value × (current power / 10000)
```

So `Vampire.DamageFactor.AttackBonus: 0.3` means “+30% at full power”, and only +15% at half power.

- Power is **not** written to disk every second. `data.yml` is written on a conversion, a cure, a revert, a truce-timer change, `/sn save`, and shutdown.

### Conversion

Only three entry points rewrite a race, all in `SuperNManager`:

| Method | Meaning |
|---|---|
| `convert(player, type[, power])` | Become the given race; records `oldType` / `oldPower` |
| `cure(player)` | Return to human; if `oldType` was priest, return to priest |
| `revert(player)` | Swap with `oldType` (used by `/sn convert` when going back) |

A conversion resets the truce, updates the name colour, refreshes bounties, and clears the player’s wolves, ghoul bond and guardian angel.

---

## 2. The nine identities

| Race | Starting power | Role | Main price |
|---|---:|---|---|
| Human | 0 | The starting point; where every conversion path begins | No abilities |
| Vampire | 10,000 | Night mobility, steady growth, feeding on combat | Sunlight, wooden weapons, cannot eat food, drowning costs power |
| Werewolf | 5,000 | Night melee burst and wolf packs | **Almost every active ability and bonus stops working by day** |
| Ghoul | 5,000 | Heavy brawling, damage soaking, summoning zombies | Water damage every second, most weapons banned |
| Priest | 10,000 | Suppressing the supernatural, healing, exorcism, guardian angel | Cannot wear any armor |
| Demon | 10,000 | Fire, fireballs, crowd control, Nether adaptation | Loses power outside the Nether unless standing in fire/lava; cannot wear armor |
| WitchHunter | 10,000 | Archery, bounties, anti-supernatural | Leather only; nearly all melee weapons banned |
| EnderBorn | **0** | Ender-pearl economy, power theft, short teleports | Diamond/copper/netherite tools and swords banned; human again after 5 deaths |
| Angel | **0** | Healing, purification, summoning animals, no fall damage, water charging | Gold/diamond armor is removed; cannot use a diamond sword on animals |

> EnderBorn and Angel call `convert` without a starting power, so they begin at **0** and have to earn it.

---

## 3. Race details

### Human

An ordinary player with no active abilities. The “gameplay” is that **the way you die decides what you become**:

| Death condition | Result |
|---|---|
| Fall to death while holding a **feather** in the main hand | → Angel |
| Die in the Nether to fire/lava while wearing **full leather** | → Demon |
| Be killed by a **zombified piglin** in the Nether | → Ghoul |
| Be killed by an **untamed wolf at night** | → Werewolf |
| Right-click a gold-block altar and pay the materials | → Vampire |
| Right-click a church diamond-block altar and pay the materials | → Priest |
| Kill **3 different** supernatural types without dying | → Witch hunter invitation |
| Right-click a **clay block** while holding an ender pearl | → EnderBorn |

When a human kills a supernatural, `SNEntityMonitor` records the victim’s `superType`; once three distinct values are collected, an invitation follows 10 seconds later.

---

### Vampire

**Turning**: gold-block altar + surrounding obsidian<br>
**Cure**: lapis-block altar + surrounding glowstone

| Item | Detail |
|---|---|
| Altar centre | `Vampire.Altar.Infect.Material` = `GOLD_BLOCK` |
| Surrounding blocks | `Vampire.Altar.Infect.Surrounding.Material` = `OBSIDIAN`, at least `20` within radius `7` |
| Materials | Mushroom stew ×1, bone ×10, gunpowder ×10, redstone ×10 |
| Permission | `supernatural.player.shrineuse.vampire` |
| Cure altar | `LAPIS_BLOCK` + 20 `GLOWSTONE` within radius 7 |
| Cure materials | Water bucket ×1, milk bucket ×1, sugar ×20, wheat ×20 |

**Passive**

- **Immune to fall damage.**
- **Drowning**: with power > 90, spends 90 and cancels the damage; otherwise the damage lands.
- **Wooden weakness**: a melee hit from an item in `Material.Wooden` (wooden sword/axe/shovel/pickaxe/hoe, stick) deals **+150%**. `BOW` is in that list too, but projectile damage returns early, so **arrows do not trigger the weakness**.
- **Other melee reduction**: non-wooden melee damage from players is reduced by **20%** at full power (`Vampire.DamageFactor.DefenseBonus: 0.8`).
- **Passive growth**: +45 power every 3 seconds (`Time.PowerGained: 15` per second).
- **Regeneration**: 1 HP every 3 seconds, costing 60 power; no regeneration at 60 power or below.
- **Sunlight**: burns continuously when exposed to the sky by day. A golden helmet (`Burn.HelmetProtection`), water, rain, a roof, the Nether, night, or `supernatural.player.preventsundamage` prevents it.
- **Cannot eat normal food**: any item in `Material.Food` has its consume event cancelled with a message that vampires must drink blood.

**Active**

| Input | Effect | Cost |
|---|---|---|
| Left-click · poppy (`Materials.Jump`) | Super jump upward, initial speed 1.2 | 1,000 |
| Left-click · book (`Spell.Material`) | Teleport to the saved point | 9,000 |
| Right-click · poppy (`TeleportMarker.Material`) | Save the current position as the teleport point | Free |

Teleport restrictions: the point must be in the **same world**; a point in another world or an unloaded world is refused with a message, and the point is not lost.

**Gains and costs**

- Kill a creature: +100; kill a player: +500 (only if the victim has more than 500 power); death: **−10,000**.
- Killing someone on the human side has a **35%** chance to turn them into a vampire (`Supernatural.SpreadChance`).
- **Truce**: at peace with 41 hostile mobs by default; attacking one breaks the truce for 120 seconds (`Supernatural.Truce.BreakTime`).

---

### Werewolf

**Turning**: be killed by a wild wolf at night<br>
**Cure**: brew and use a Wolfbane potion by day

| Item | Detail |
|---|---|
| Trigger item | `Were.Wolfbane.Trigger` = `BOWL` (an empty bowl) |
| Use | **By day**, left-click with the empty bowl |
| Recipe | Dandelion, poppy, red mushroom and brown mushroom ×10 each, every other flower ×1, bowl ×1 |
| Permission | `supernatural.player.wolfbane` |

**Passive**

- **Night attack bonus**: `Were.DamageFactor.AttackBonus: 5` → **+500%** at full power (+250% at the starting 5,000). **Night only.**
- **Fall reduction**: `Were.DamageFactor.Fall: 0.5` → half fall damage.
- **Night regeneration**: 1 HP every 5 seconds.
- **Wolf truce**: `Were.WolfTruce: true`.

**Active (summon and dash are night-only)**

| Input | Effect | Cost |
|---|---|---|
| Left-click · porkchop | Summon a tamed wolf (maximum 5) | 2,000 + 1 porkchop |
| Left-click · feather | Dash forward, initial speed 4 | 400 |

> Using either by day prints “Cannot use this ability during the day.” and costs nothing.

**Eating for power (day or night)**

| Input | Effect | Cost |
|---|---|---|
| Right-click **air** · any food | +100 power, +6 hunger | 1 food item |

Bread does nothing (the plugin says werewolves gain no power from bread). **By day**, eating stops when the hunger bar is full; **at night**, full hunger does not prevent eating for power.

**Restrictions**

- Weapons are banned at night (`Were.Weapon.Restrictions`: wooden/stone/iron/gold/diamond/copper/netherite swords and tools, plus bow and stick).
- By day weapons are allowed, but there is no attack bonus either.

**Gains and costs**

- Kill a creature: +20; kill a player: +100 (only if the victim has more than 100 power); death: −2,000.
- Killing someone on the human side at night has a 35% chance to spread lycanthropy.

---

### Ghoul

**Turning**: be killed by a zombified piglin in the Nether<br>
**Cure**: church holy light (chance), priest Exorcise/Purify, or `/sn cure`

**Passive**

- **Immune to fall damage.**
- **Water weakness**: standing in water deals **−4 HP per second** and prints a message that ghouls are dissolving and must get out. A boat or `supernatural.player.preventwaterdamage` prevents it.
- **Weapon immunity**: a hit from a diamond or netherite sword deals zero damage (`Ghoul.Immunity`).
- **Melee reduction**: incoming player melee damage is reduced by **35%** at full power.
- **Attack bonus**: `Ghoul.DamageFactor.AttackBonus: 2` → **+200%** at full power.
- **Regeneration**: 1 HP every 10 seconds; **no regeneration while it is raining and the ghoul is exposed**.

**Active**

| Input | Effect | Cost |
|---|---|---|
| Left-click · porkchop | Summon a zombie (the area must allow spawning) | 1,000 |
| Left-click · bone | Form an Unholy Bond with a supernatural player | 50 |

**Unholy Bond**: while the bond is active, damage to the bonded player is **halved**, and part of it is transferred to the ghoul; each transfer costs the ghoul another 50 power. Conditions: the ghoul is online, alive, in the same world, within 10 blocks, and has more than 50 power.

**Restrictions**

- 37 weapons banned: bow, stick, and every wooden/stone/iron/gold/diamond/copper/netherite sword and tool.
- **Truce**: at peace with 6 undead types — zombie, zombie villager, drowned, husk, zombified piglin, giant.

**Gains and costs**

- Kill a creature: +200; kill a player: +1,000 (only if the victim has more than 1,000 power); death: −2,000.
- Killing someone on the human side has a 35% chance to spread the curse.

---

### Priest

**Turning**: church diamond-block altar + materials<br>
**Cure**: right-click the church altar with coal (“insult the Church”)

| Item | Detail |
|---|---|
| Altar | `Priest.Church.AltarMaterial` = `DIAMOND_BLOCK` |
| Location | Must be within **10 blocks** of any registered church |
| Materials | Gold ingot ×4, glowstone dust ×4, redstone ×8, bread ×30 |
| Permission | `supernatural.player.shrineuse.priest` |

**Passive**

- Attacks against the **supernatural** deal **+100%** damage at full power and set the target on fire for 50 ticks; **demons are not ignited**.
- No bonus against the human side.
- **Cannot harm animals** (wolves excepted).
- **Cannot wear any armor** (`Priest.Armor` contains only `AIR`; anything else is removed and dropped).
- No weapon restriction by default (`Weapon.Restrictions: [none]`).

**Spells**: hold the material and **attack (left-click) a player**.

| Material | Spell | Cost | Effect |
|---|---|---:|---|
| Feather | Banish | 4,000 | Teleports a supernatural target to the banish point; requires a PvP area |
| Sugar | Exorcise | 9,000 | Returns a supernatural target to humanity |
| Flint | Purify | 1,000 | Returns a supernatural target to humanity, but the target must also hold flint |
| Paper | Heal | 1,000 | Heals a non-supernatural target for +10 HP |
| Book | Drain | 1,000 | Steals **15%** of the target’s current power |
| White wool | Guardian Angel | 5,000 | Gives a non-supernatural target one lethal-hit reprieve |

> Since 1.5.0, Banish refuses to cast when no banish point is set, costs nothing, and tells the admin to run `/sn setBanish`.

**Guardian Angel**: the next **lethal** hit on the target is cancelled, the target returns to 20 HP, and the guardian is consumed. A priest can guard only one person at a time; guarding another removes the old one first.

**Two uses of the church altar**

- **A priest right-clicks**: every donation item in the inventory is consumed and converted to power. Apple 9,000, cod 510, cooked cod 500, cooked porkchop 210, bread 80 (per item).
- **Any other supernatural right-clicks**: torn apart by holy light — health is set directly to 0 (the damage cause is recorded as a block explosion). A ghoul has a **25%** chance (by default, `SpreadChance − 0.1`) to be cleansed back to humanity instead.

> ⚠️ This is not a safe zone. A vampire, werewolf, demon or enderborn touching the church altar **dies on the spot**.

**Remote donation**: left-click with an empty bowl to consume one donation item from the inventory and receive **50%** of its normal power reward.

**Gains and costs**: death −2,000; killing creatures or players grants no power. Power comes from donations.

---

### Demon

**Turning**: wear full leather, enter the Nether, and die to fire/lava; or be converted by a demon with netherrack<br>
**Cure**: drown in a cold biome while carrying at least 30 snowballs

| Item | Detail |
|---|---|
| Nether check | Checked once when entering a Nether portal; checked again at death for full leather |
| Conversion | A demon hits a target with `NETHERRACK`, spending 2,000 power |
| Cure | Drowning death + a cold biome (taiga, snowy plains, frozen ocean, frozen river, snowy slopes, etc.) + `SnowballAmount` snowballs |

**Passive**

- **Immune** to fire, fireball/explosion, lava and fall damage.
- **Lava charging**: standing in lava heals 1 HP and grants +40 power (about once every 2 seconds).
- **Power leak outside the Nether**: when not in the Nether and not standing in fire/lava, **−20 power every 5 seconds**.

**Active**

| Input | Effect | Cost |
|---|---|---|
| Left-click · redstone | Launch a fireball (10 damage, 200 fire ticks, no terrain damage) | 2,000 |
| Left-click · ink sac | Create a 3×3×3 cobweb at the target location for 10 seconds | 1,000 |
| Hit a player with netherrack | Convert the target into a demon | 2,000 |

> Since 1.5.0, a target that is already a demon is refused, so the hit lands as an ordinary attack instead of silently costing 2,000.

**Restrictions**: cannot wear any armor (`Demon.Armor` contains only `AIR`); no weapon restriction by default.

**Gains and costs**: kill a creature +20; kill a player +100 (only if the victim has more than 100 power); death **−10,000**.

---

### WitchHunter

**Turning**: kill 3 different supernatural types as a human → receive an invitation → right-click the hall’s iron door<br>
**Cure**: kill yourself (“poor bow skills”)

| Item | Detail |
|---|---|
| Invitation | A human kills 3 **different** `superType`s without dying |
| Invitation delay | 200 ticks (10 seconds) |
| Joining | Right-click an iron door with a sign within 5×5×5 whose lines contain `WitchHunter.Hall.Message` |
| Leaving | Be killed by yourself (suicide) → automatically returned to humanity |

**Passive**

- **Fall reduction**: `WitchHunter.FallReduction: 3` → fall damage −3.
- **Bounties**: on server start, 5 random supernatural targets are drawn and announced server-wide; completing one immediately draws another.
- **Leather only** (`WitchHunter.Armor` contains `AIR` and the four leather pieces).

**Archery**: left-click the air with a bow to cycle arrow types. The order comes from `WitchHunter.ArrowTypes`, default:

```
fire → triple → power → grapple → normal → …
```

| Arrow | Effect | Cost |
|---|---|---:|
| Fire | Sets the target on fire for 100 ticks; ignites burnable blocks it hits | 100 |
| Triple | Fires 3 arrows (4 ticks apart) | 100 |
| Power | **×3 damage** (`+200%`); cannot be used again for 15 seconds | 1,000 |
| Grapple | Pulls the player toward the hit point | 500 |
| Normal | A vanilla arrow | 0 |

> Special arrows are refused outside PvP areas with a message. Since 1.5.0, having no arrows also prints a clear message.

**Restrictions**: 35 weapons banned (wooden/stone/iron/gold/diamond/copper/netherite swords and tools; **the bow is not on the list**).

**Gains and costs**

- Kill a creature: +0; kill a player: +2,000 (only if the victim has more than 2,000 power); death: −500.
- Killing a bounty target grants an extra **+8,000** (10,000 total).
- A killed bounty target is removed and replaced automatically.

---

### Angel

**Turning**: fall to death while holding a feather<br>
**Cure**: **none in game**

> `isSuper()` treats an angel as part of the human side, while every purification spell (priest or angel) requires a supernatural target. An angel therefore cannot be purified. Only an admin’s `/sn cure` returns one to humanity.

**Passive**

- **Immune to fall damage.**
- **Water charging**: +50 power every 10 seconds.
- **Cannot use a diamond sword on animals** (the hit is cancelled with a message).
- **Armor restriction**: gold and diamond armor pieces are removed and dropped.

**Active**

| Input | Effect | Cost |
|---|---|---|
| Left-click · dandelion | Jump upward, initial speed 1.2 | 1,000 |
| Hit a player · feather | Heal the target for +5 HP | 3,000 |
| Hit a player · paper | Purify a supernatural target | 6,000 |
| Left-click · beef | Summon a cow in front / beside the clicked face | 5,000 + 1 beef |
| Left-click · bone | Summon a tamed wolf | 5,000 + 1 bone |
| Left-click · porkchop | Summon a pig | 5,000 + 1 porkchop |

> Summoning searches, in order, the cell beside the clicked face, the block above, two blocks in front, then one block in front, for **ground an animal can stand on**, so it is not spawned inside a wall.

**Gains and costs**: killing a monster grants +30; death has no penalty; killing players grants nothing.

---

### EnderBorn

**Turning**: right-click a clay block with an ender pearl; be killed by an enderborn (10%); or trade pearl hits with another pearl-holding player<br>
**Cure**: die **5 times** and return to humanity

| Item | Detail |
|---|---|
| Clay turning | Right-click a clay block; consumes 1 ender pearl |
| Pearl duel | When both players hold an ender pearl, the attacker converts the target |
| Kill conversion | An enderborn’s kill rolls `EnderBorn.Convert.Chance` (default 0.1) |
| Cure | 5 cumulative deaths; the counter is in memory only and **resets on relog** |

**Passive**

- **Attack bonus**: a 35% chance to add **+30%** at full power.
- **Pearl guard**: holding an ender pearl with more than 500 power reduces incoming damage by **50%**, costing 500 power each time.

**Active**

| Input | Effect |
|---|---|
| Left-click · ender pearl | Toggle “pearl teleport” on/off |
| Right-click · ender pearl (toggle **on**) | Normal vanilla teleport |
| Right-click · ender pearl (toggle **off**) | The pearl is consumed and converted into **+100 power** |

**Restrictions**: diamond/copper/netherite tools and swords are banned (15 items); no armor restriction.

**Gains and costs**: kill a creature +50; kill a player and **steal 50** from them (they lose 50), with a 10% chance to convert them; death −300.

---

## 4. Shared systems

### Tick cadence

Every “per second” or “every few seconds” effect is driven by the same 1-second cycle, but **the actual cadence differs per effect**:

| Effect | Actual cadence | Amount |
|---|---|---|
| Vampire: regeneration / sunlight ignition / passive power | Every **3 s** | 1 HP / ignition / +45 |
| Ghoul: regeneration | Every **10 s** | 1 HP |
| Ghoul: water damage | Every **1 s** | −4 HP |
| Werewolf: regeneration (night only) | Every **5 s** | 1 HP |
| Angel: water charging | Every **10 s** | +50 |
| Demon: out-of-Nether power leak | Every **5 s** | −20 |
| Truce recovery countdown | Every **3 s** | −3 s |
| Armor legality check | Every **1 s** | Drops illegal armor |

> There is **one clock for the whole server**: `SNTaskTimer` advances `taskCounter` once per tick, then dispatches to each online player. The number of players does not change the cadence.

### Truce

| Race | At peace with | Config |
|---|---|---|
| Vampire | 41 hostile mobs (creeper, skeleton, zombie, enderman, spider, wither, warden, ghast, phantom, ender dragon, …) | `Vampire.Truce.Creatures` |
| Ghoul | 6 undead types | `Ghoul.Truce.Creatures` |
| Werewolf | Wolves | `Were.WolfTruce` |

During a truce those mobs **do not target you**, and damage already on its way is refused. A vampire or ghoul that attacks a truce mob breaks the truce; it recovers after `BreakTime` (default 120,000 ms = 120 seconds), and recovery clears any mob currently targeting you.

> The werewolf’s wolf truce is only a switch (`Were.WolfTruce`). It has no break timer and does not participate in the `truce` countdown above.

### Bounty

- On server start, `WitchHunter.Bounty.MaxNumber` (default 5) random supernatural players are drawn and announced server-wide.
- Killing a bounty target with more than 2,000 power grants +2,000 base and +8,000 bounty, then removes the target and draws a new one.
- `/sn killlist` shows the list; `/sn rmTarget <player>` removes a target manually and draws a replacement.
- The bounty list is in memory only; a restart draws it again.

### Armor and weapon checks

- **Armor**: checked every second. A piece not on the race’s allowed list is removed, dropped at the player’s feet, and a message explains that the race cannot wear it.
- **Weapons**: checked on hit. A banned weapon sets that hit’s damage to zero and prints a message.
- Three races default to `[none]`: `none` is not a valid material and resolves to `null`, so `contains()` is always false — **there is effectively no restriction**. That is the real default behaviour; do not read it as “all weapons banned”.

### Multi-world

With `MultiWorld: true`, only players holding `supernatural.world.enabled` trigger supernatural rules. The permission defaults to true for everyone, so the practical effect is usually “all enabled”; to disable rules per world, revoke that node per world with a permissions plugin.

### Chat and login

- `EnableChatColors: true` colours player names by race (vampire dark purple, werewolf blue, ghoul dark gray, priest gold, witch hunter green, demon red, enderborn light purple, angel aqua, human white).
- `EnableLoginMessage: true` broadcasts “Vampire xxx has joined the server.” on join.
- `Spanish: true` switches some command and login messages to Spanish; it is not a full localization.

### Whitelist / sign-up

With `EnableJoinCommand: false` (the default), everyone participates automatically. When enabled, `/sn join` adds the player to `WhitelistedPlayers` in `whitelistYaml.yml`.

> This mechanism has limits in the current version: `/sn join` only changes an in-memory configuration object and never calls save, and the whitelist check during conversion only blocks “a non-human converting again”. For strict admission control, use a permissions plugin. See **[FAQ](FAQ)** for details.

---

## 5. Differences from the README

The repository README continues the original documentation and covers the main gameplay, but it does not cover everything added since:

- The README says “eight supernatural races”. More precisely there are **8 supernatural races plus the human starting point**, i.e. 9 `superType`s; do not forget to count human.
- The README’s “Joining and leaving” lists only the 6 classic races; **Angel and EnderBorn** are covered by a single sentence pointing at `/sn classes`.
- The README lists `/sn power <playername> [amount]` as an admin command, but the implementation sets `senderMustBePlayer = true`, so **the console cannot run it**.
- The README’s permission table names `supernatural.player.shrineuse`; `plugin.yml` actually splits it into `.vampire` and `.priest`.

This Wiki describes the **actual behaviour of the code**.
