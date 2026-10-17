# Commands and Permissions

All commands live under `/sn` (the only command registered in `plugin.yml`). This page lists each subcommand’s parameters, permission, console availability and effect, followed by every permission node and its default.

---

## 1. Command reference

### Player commands

| Command | Parameters | Permission | Console | Purpose |
|---|---|---|---|---|
| `/sn help` | — | `supernatural.command.help` | ✅ | Command list; adds `/sn admin` when the sender has `adminhelp` |
| `/sn power` | — | `supernatural.command.power` | ❌ player only | Show your race and current power |
| `/sn list` | — | `supernatural.command.list` | ✅ | List online players by race |
| `/sn classes` | — | `supernatural.command.classes` | ✅ | List every race with a one-line description |
| `/sn killlist` | — | `supernatural.command.killlist` | ❌ player only | Show the witch hunter bounty list |
| `/sn join` | — | none | ❌ player only | Add the player to the sign-up list when `EnableJoinCommand: true` |

### Admin commands

| Command | Parameters | Permission | Console | Purpose |
|---|---|---|---|---|
| `/sn admin` | — | `supernatural.admin.command.adminhelp` | ✅ | Admin command list |
| `/sn cure` | `[player]` | `supernatural.admin.command.cure` | ✅ (player name required) | Return to humanity; if the old race was priest, return to priest |
| `/sn convert` | `[player] <race>` | others: `…command.curse`; self: `…partial.curse` | ✅ (both parameters required) | Convert or revert to a race |
| `/sn power` | `[player] [amount]` | view: `supernatural.command.power`; modify: `…admin.command.power` | ❌ player only | View, add or subtract power |
| `/sn reset` | `[player]` | `supernatural.admin.command.reset` | ✅ | Set power to zero (internally −10000, then clamped) |
| `/sn rmTarget` | `[player]` | `supernatural.admin.command.rmtarget` ⚠️ | ✅ | Remove a bounty and draw a replacement |
| `/sn reload` | `[config / data]` | `supernatural.admin.command.reload` | ✅ | Defaults to config |
| `/sn save` | — | `supernatural.admin.command.save` | ✅ | Save `data.yml` and `config.yml` |
| `/sn restartTask` | — | `supernatural.admin.command.task` ⚠️ | ❌ player only | Restart the passive-ability timer |
| `/sn setChurch` | — | `supernatural.admin.command.setchurch` | ❌ player only | Clear and register the current position as the only church |
| `/sn church` | `<add / remove / list / clear>` | `supernatural.admin.command.church` | `list`/`clear` ✅; `add`/`remove` need a player | Manage multiple churches |
| `/sn setBanish` | — | `supernatural.admin.command.setbanish` | ❌ player only | Set the banish point |

> ⚠️ The two flagged nodes (`…command.rmtarget`, `…command.task`) are checked in code but **are not declared in `plugin.yml`**. Undeclared permissions behave like `op`: admins can use them, ordinary players cannot, and permissions-plugin autocomplete will not show them.

---

## 2. Behaviour details

### `/sn convert`

Three branches:

| Condition | Behaviour |
|---|---|
| Target race == current race | Only prints “already” |
| Target race == `oldSuperType` | Calls `revert()` and returns to the previous race |
| Anything else | Calls `convert()` and records the current race as old |

- The target type must be in `Supernatural.Types`, otherwise it prints `Supernatural Type invalid!`.
- From the console both parameters are required; one parameter prints `Missing player!`.
- A player giving only one parameter needs `supernatural.admin.partial.curse` (“change yourself only”).

### `/sn power`

- No parameters: prints `You are a <type> and your current power level is: <n>`.
- One parameter: add/subtract for yourself; two parameters: for someone else.
- An amount ≥ 10000 is changed to **9999** (then the 0–10000 clamp settles it).
- Negative amounts are allowed and subtract power; if the target holds `supernatural.admin.infinitepower`, **every negative change is silently refused**.
- Because `senderMustBePlayer = true`, **the console cannot use this command**.

### `/sn reset`

Runs `alterPower(-10000)`, then `setPower` clamps to 0. It does not change the race, only power.

> If the target holds `supernatural.admin.infinitepower`, the negative change is refused and `reset` **appears to do nothing**. Remove the permission first.

### `/sn cure`

- Target’s `oldSuperType` is `priest` → `revert()`, back to priest.
- Otherwise → `cure()`, back to human with power set to zero.

### `/sn reload`

| Parameter | Behaviour |
|---|---|
| none / `config` | Re-runs configuration loading |
| `data` | Re-reads `data.yml` and replaces the in-memory player list |

`/sn reload` does not write missing default keys; restart to verify new configuration.

### `/sn church`

| Subcommand | Behaviour |
|---|---|
| `add` | Add the current position to the church list and save |
| `remove` | Remove the nearest church within 10 blocks; otherwise report none |
| `list` | Print every church (`world,x,y,z`) |
| `clear` | Remove every church |

No argument is equivalent to `list`.

### `/sn setChurch`

**Clears every church, then registers the current position.** Use `/sn church add` to keep several.

### `/sn rmTarget`

- No argument: remove yourself from the bounty list (anyone with the permission can).
- With an argument: remove that player and immediately draw a replacement.
- If the target is not on the list, it prints `is not an active target.`.

### `/sn killlist`

The code only prints `You are not a WitchHunter!` to a non-hunter, **then prints the list anyway**. It is not a strict class-locked command.

---

## 3. Permission nodes

### Player side

| Node | Default | Purpose |
|---|---|---|
| `supernatural.command.help` | `true` | `/sn help` |
| `supernatural.command.list` | `true` | `/sn list` |
| `supernatural.command.power` | `true` | `/sn power` view |
| `supernatural.command.classes` | `true` | `/sn classes` |
| `supernatural.command.killlist` | `true` | `/sn killlist` |
| `supernatural.player.shrineuse.vampire` | `true` | Use vampire altars (infect/cure) |
| `supernatural.player.shrineuse.priest` | `true` | Use the priest altar |
| `supernatural.player.wolfbane` | `true` | Brew Wolfbane |
| `supernatural.player.preventwaterdamage` | `false` | Ghoul immunity to water damage |
| `supernatural.player.preventsundamage` | `false` | Vampire immunity to sunlight |
| `supernatural.player.witchhuntersign` | `true` | Create WitchHunter signs |
| `supernatural.world.enabled` | `true` | Whether this player is affected by supernatural rules (with `MultiWorld`) |

### Admin side

| Node | Default | Purpose |
|---|---|---|
| `supernatural.admin.infinitepower` | `op` | Power never decreases; conversions/joins refill to 10000 |
| `supernatural.admin.partial.curse` | `op` | Change your own race (`/sn convert <type>`) |
| `supernatural.admin.command.adminhelp` | `op` | `/sn admin` |
| `supernatural.admin.command.cure` | `op` | `/sn cure` |
| `supernatural.admin.command.curse` | `op` | `/sn convert <player> <type>` |
| `supernatural.admin.command.power` | `op` | `/sn power <player> <amount>` |
| `supernatural.admin.command.reset` | `op` | `/sn reset` |
| `supernatural.admin.command.reload` | `op` | `/sn reload` |
| `supernatural.admin.command.save` | `op` | `/sn save` |
| `supernatural.admin.command.setchurch` | `op` | `/sn setChurch` |
| `supernatural.admin.command.church` | `op` | `/sn church …` |
| `supernatural.admin.command.setbanish` | `op` | `/sn setBanish` |
| `supernatural.admin.command.rmtarget` | undeclared (effectively op) | `/sn rmTarget` |
| `supernatural.admin.command.task` | undeclared (effectively op) | `/sn restartTask` |

### Wildcards

`plugin.yml` defines these parents so a permissions group can grant a whole set:

| Node | Includes |
|---|---|
| `supernatural.*` | Every declared node |
| `supernatural.command.*` | The five player commands |
| `supernatural.player.*` | Altars, Wolfbane, water/sun immunity, signs |
| `supernatural.player.shrineuse.*` | Vampire altar + priest altar |
| `supernatural.admin.*` | Admin abilities and **declared** admin commands (`rmtarget` / `task` are not included) |

---

## 4. Where permissions change gameplay

Some permissions are not just “may I run this command”; they change the rules:

| Permission | Easily missed effect |
|---|---|
| `supernatural.admin.infinitepower` | **Every negative power change is silently refused.** OP holds it by default, so an OP sees no power costs, no demon drain and never `Not enough power`. Since 1.5.0, the first time it applies the player gets a private explanation. |
| `supernatural.world.enabled` | Only participates when `MultiWorld: true`; everyone has it by default. To disable rules per world, revoke it per world with a permissions plugin. |
| `supernatural.player.preventsundamage` | Lets a vampire stand in sunlight without burning; no golden helmet needed. |
| `supernatural.player.preventwaterdamage` | Makes a ghoul immune to water damage. |
| `supernatural.player.shrineuse.*` | Without it, an altar first gives the “this looks like an altar” message and then refuses — it is not completely silent. |

---

## 5. Console restrictions at a glance

These commands set `senderMustBePlayer = true`; from the console they return “This command, sn xxx, is player-only”:

```
/sn power
/sn killlist
/sn restartTask
/sn setChurch
/sn setBanish
/sn join
```

`/sn church add` and `/sn church remove` allow the console at the command level, but the implementation requires `sender instanceof Player`; the console gets “Only a player can …”.

The console can use: `help`, `admin`, `list`, `classes`, `cure`, `convert`, `reset`, `rmTarget`, `reload`, `save`.
