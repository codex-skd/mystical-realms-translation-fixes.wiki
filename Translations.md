# Translations

> Applies to Mystical Realms Translation & Fixes 1.0.1 for Minecraft 1.21.1.

## What is translated

| | |
| --- | --- |
| Namespaces with `es_es.json` | **93** |
| Display keys | **14,755** |
| Patchouli guidebook entries | **188** |
| Villager dialogue table | **1** |

## How the merge works — why this is safe

Minecraft does not take one mod's `lang` file and overwrite another's. **It merges every
loaded resource pack's `lang` files**, later packs supplying keys that earlier ones did not.

That is what makes this pack safe to install. It can supply only the keys a mod is missing,
so it never has to *replace* a mod's own Spanish. Nothing a translator did for a mod
upstream gets clobbered, and if a mod later adds its own translation for a string, the two
coexist.

The practical result: for each of the 93 namespaces there are three cases.

| The mod ships | This pack supplies | Net effect |
| --- | --- | --- |
| Complete Spanish | nothing | No change — the mod was already fully translated |
| No Spanish | every key | Fully Spanish |
| Partial Spanish | only the missing keys | Spanish, completed |

The third case is why the pack's key count is not simply "everything". A mod that already
translated 40 strings is only credited with the ones it lacked.

## Guidebook translations

Beyond `lang`, **188 Patchouli guidebook entries** are translated for three mods:

| Mod | Content |
| --- | --- |
| Apotheosis | `apoth_chronicle` — the addon chronicle: affixes, gems, rarities, spawners, bosses, world tiers, all Patchouli categories and tables |
| Butchery | `butchers_guide` — blocks, equipment, items, resources and the boss guide |
| Iron's Spellbooks | `iss_guide_book` — schools, spell books, casting implements and the four progression chapters |

Patchouli book content is structured, not flat: each entry carries page types, icons,
categories and layout alongside the prose. Translating it means supplying Spanish for the
text while leaving all of that structure intact, so the books stay navigable.

## The villager dialogue table

`assets/bettervillageranimations/dialogue/es_es.json` translates the villager speech-bubble
lines that **Better Villager Animations** keeps as hardcoded Java strings. Because they live
in code rather than in a `lang` file, no ordinary resource pack can translate them — a mod
cannot be patched by a pack.

That is what `mystical_realms_modpack_fixes` is for. Its eighth patch overlays that
mod's dialogue with Spanish when the client language is `es_es`, and it reads the table
**from a resource pack at runtime rather than bundling it**.

So the two are a pair, and both halves are needed:

| | |
| --- | --- |
| `mystical_realms_modpack_fixes` | the code patch that reads the table |
| **this pack** | the table itself |

With this pack installed but the mod absent, the table is simply unused. With the mod
installed but no table, **the overlay does nothing, silently** — no warning, no visible
difference. See [Compatibility](Compatibility).

## Source text

Translations start from each mod's own `en_us.json`, so they track the mod's current
wording. Where a mod's English changed, the key is translated fresh rather than carried over
from an older version.

## Coverage

Per-mod coverage changes release to release as mods are added and re-translated. The
authoritative per-release list is in the project's `CHANGELOG.md`; the 93 namespaces
currently shipped are catalogued in `NOTICE`, along with which mod each one belongs to.

## Mods that need no translation

Roughly a third of a large modpack already ships complete Spanish. Those appear in neither
the 93 namespaces nor the key count, because there is nothing for this pack to do about them.
That is expected.