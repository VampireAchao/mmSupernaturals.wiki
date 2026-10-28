# mmSupernaturals

![mmSupernaturals cover art](https://raw.githubusercontent.com/VampireAchao/mmSupernaturals/master/docs/mmSupernaturals-cover-v3.png)

A Paper plugin that gives players a **race**: everyone starts as an ordinary human until something turns them into something else.

Eight supernatural races — Vampire, Ghoul, Werewolf, Demon, Priest, WitchHunter, Angel and EnderBorn — each with its own abilities, its own way of turning people, and its own counters. Most of them also have a way back to humanity. Nearly every active ability costs **Power**; the cap is 10,000, and anything that scales with power scales linearly with the current amount.

| Item | Value |
|---|---|
| Current version | **1.5.1** |
| Server | Paper **26.3** (`api-version: 26.3`) |
| Java | **25** |
| Build | Maven (`mvn package`) |
| License | GPL-3.0 |
| Requirements | None hard; WorldGuard is an optional soft dependency (`softdepend`) |

*Not an official Minecraft product. Not approved by or associated with Mojang, Microsoft, or NetEase.*

> This is a community-maintained fork. The project began in 2011 as the Bukkit plugin *Supernatural Players* by Matt “Matterz” Walker, later edited by mmiillkkaa. The original repository and its download page are gone; FaeyUmbrea kept an archived fork alive, and [VampireAchao](https://github.com/VampireAchao) moved it to Maven and modern Paper and maintains it today.

---

## What problem it solves

Vanilla PvP is symmetrical: two players with the same sword deal the same damage. mmSupernaturals breaks that symmetry and replaces it with **asymmetric identities plus a resource economy**:

- Every race has a clear **strength** (werewolf night fighting, ghoul damage soaking, witch hunter archery, demon fire) and a clear **price** (sunlight, water, daytime, armor, weapon restrictions).
- Turning is not a menu click. It is **something that happens in the world**: build an altar, die under specific conditions, be killed by a specific mob, or slay three different kinds of supernatural.
- Turning back also costs something: another altar, a brewed potion, or drowning in icy water while carrying snowballs.
- The races form a **food chain**: priests suppress the supernatural, witch hunters hunt it, the supernatural hunts humans, and humans can be turned.

---

## Core features

- **Nine identities**: Human (the starting point) plus Vampire, Ghoul, Werewolf, Demon, Priest, WitchHunter, Angel and EnderBorn.
- **Power-driven**: kills, food, lava, water, and the passage of time all feed or drain different races in different ways.
- **Altars and rituals**: gold for the bite, lapis for the cure, diamond for ordination; materials and surrounding-block counts are configurable.
- **Truces**: vampires are at peace with 41 hostile mobs by default, ghouls with 19 grave mobs (both the zombie and the skeleton family, the phantom, the creeper and the enderman); attacking one breaks the truce for 120 seconds.
- **Bounties**: witch hunters start with five random targets; completing one immediately draws another.
- **Guardian Angel**: a priest can turn one lethal hit into a full-health survival.
- **Multiple churches**: a server can register any number of churches; a priest altar only answers within 10 blocks of one.
- **A real test harness**: unit tests plus scenario tests that boot an actual Paper server and drive fake players through complete flows.

---

## Quick start (30 seconds)

1. Download `mmSupernaturals-1.5.1.jar` from [Releases](https://github.com/VampireAchao/mmSupernaturals/releases) and drop it into your server’s `plugins/` directory.
2. Start Paper 26.3 on Java 25. The plugin writes its own `config.yml`; no command is needed to begin playing.
3. In game, run `/sn classes` to see the races and `/sn power` to see your own race and power.
4. As an admin, add two locations: stand at the church and run `/sn setChurch`; stand at the banish destination and run `/sn setBanish`.

Full instructions: **[Installation](Installation)**.

---

## Documentation map

| What you want to know | Read |
|---|---|
| What the project is and how it plays | This page + **[Features](Features)** |
| How to install, build, and run the test server | **[Installation](Installation)** |
| How the code is organized, what the core classes do, how events flow | **[Architecture](Architecture)** |
| What every key in `config.yml` means and its default | **[Configuration](Configuration)** |
| Which commands exist and which permissions they need | **[Commands and Permissions](Commands-and-Permissions)** |
| How to complete a turning, a ritual, or a bounty step by step | **[Usage](Usage)** |
| Why an ability did nothing, or why power never drops | **[FAQ](FAQ)** |

---

## Versions and compatibility

- The plugin depends only on the Paper API and, optionally, WorldGuard. No database, no network service, no other hard dependency.
- `plugin.yml` declares `api-version: 26.3`; older servers will refuse to load it.
- Permissions are checked through Bukkit’s SuperPerms. PermissionsEx, GroupManager, bPermissions and PermissionsBukkit are detected only to print a log line; the check itself does not change.
- When WorldGuard is present, the plugin reads the `PVP` and `MOB_SPAWNING` flags of the region a player stands in. When it is absent, both are treated as allowed.

---

## Releases

The repository keeps a [CHANGELOG.md](https://github.com/VampireAchao/mmSupernaturals/blob/master/CHANGELOG.md) in Keep-a-Changelog form. The versions you are likely to meet:

| Version | Character |
|---|---|
| **1.5.1** | Fix-only. No configuration key changed (172 in both versions), `plugin.yml` unchanged, `data.yml` read and written the same way. Material rules are decided by tier instead of by item lists, an ability that costs exactly what you hold is now payable, the witch hunter’s grapple actually moves the player, and the ghoul’s truce grows from 6 creatures to 19. |
| 1.5.0 | `EnderBorn.Convert.Chance` becomes a setting; saved power is clamped on load; a banish with no banish point costs nothing. |
| 1.4.1 | First published build, with the test harness. Fixed the clock advancing once per player instead of once per tick. |

A release is a tag that matches the version in `pom.xml`. The GitHub Actions workflow refuses a tag that disagrees with `pom.xml`, runs the unit tests, and publishes the jar with notes generated from the commits.

---

## Contributing

Issues and pull requests are welcome. Before submitting, run:

```bash
mvn test          # unit tests
mvn verify -Pit   # scenario tests (boots a real Paper server; slow)
```

A release is a tag that matches the version in `pom.xml` (for example `v1.5.1`); see [Releases](#releases) above for how that is enforced.

## Trademarks and non-affiliation

Minecraft is a trademark of Mojang Synergies AB, and Mojang Studios is a subsidiary of Microsoft. In
mainland China, Minecraft is published and operated by **NetEase** (网易) under an exclusive licence.
None of those three has anything to do with this repository, and none of them supports it.

The line under the title above is the wording Mojang's own usage guidelines ask for, reproduced
rather than paraphrased. What it does and does not cover is worth spelling out, because "unofficial
plugin" and "pirated server" get mistaken for each other constantly:

| | |
|---|---|
| **In this repository** | 51 source files of plugin code, its `plugin.yml`, a test harness, and the cover art above — which is original work in a blocky style, not a Mojang asset |
| **Not in this repository** | No Minecraft client or server jar, no server core (Paper, Paperclip, Spigot, Bukkit), no patched game jar, and no Mojang textures, sounds, language files or fonts. Not in the working tree, and not anywhere in the history back to 2011 — see [NOTICE](https://github.com/VampireAchao/mmSupernaturals/blob/master/NOTICE) |
| **You supply yourself** | A Paper server, and a copy of Minecraft you are licensed to run. The test harness downloads Paper into `target/` when it runs; that directory is ignored and never committed |

The plugin compiles against the Paper API as a `provided` dependency, so the published jar is about
190 KB of this project's own classes and nothing else — no game code is bundled or shaded into it.

What none of this gives you is a right to *run* a server. Running one publicly, and especially
charging for it, is a separate question, governed by the [Minecraft EULA](https://www.minecraft.net/eula)
and by local law — in mainland China by NetEase's exclusive rights, which have been enforced against
unlicensed servers both civilly and criminally. This project is a plugin. It takes no position on
your server and offers you nothing to stand on if a rights holder comes asking.

## License

This fork is released under **GNU General Public License v3.0**. The full text is in
[LICENSE](https://github.com/VampireAchao/mmSupernaturals/blob/master/LICENSE); `gpl-3.0.txt` is the same file byte for byte, kept under the name it arrived with
so that the provenance trail in [NOTICE](https://github.com/VampireAchao/mmSupernaturals/blob/master/NOTICE) still points somewhere. It inherited that licence
from the 2011–2012 continuation rather than choosing it.

That is not the whole story, and it matters if you plan to redistribute. The 2011 original
(*Supernatural Players* by Matterz) carried **GNU FDL 1.3** — a copy is kept at
[licenses/GNU-FDL-1.3.txt](https://github.com/VampireAchao/mmSupernaturals/blob/master/licenses/GNU-FDL-1.3.txt) — and whether the continuation was entitled
to relicense it under GPL-3.0 cannot be established, because both the author and that repository
are gone. [NOTICE](https://github.com/VampireAchao/mmSupernaturals/blob/master/NOTICE) lays out what is known, what is claimed, and how to reach the
maintainer if you are a rights holder with a different view.
