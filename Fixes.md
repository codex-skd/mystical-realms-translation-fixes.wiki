# Fixes

> Applies to Mystical Realms Translation & Fixes 1.0.1 for Minecraft 1.21.1.

Alongside translations, the pack repairs **four files that other mods ship broken**. A resource
pack can override any file in a mod's namespace, so all four are fixed without touching a
single mod JAR.

Three are **dead recipe references** in two Patchouli guidebooks. One is a **model that fails
to parse at startup**. None of them is a crash; they are broken links and log noise.

Every one of these four files is a *copy* of the upstream file with a change applied. The
pack's `NOTICE` itemises each one and what exactly was changed; see
[Credits and License](Credits-and-License).

## Fix 1 — Butchery `ravager_carcass` model

**Path:** `assets/butchery/models/custom/ravager_carcass.json`
**Symptom:** a model parse error on every startup, in every client.

Butchery 5.2 ships an orphan model file containing an illegal element rotation of
`angle: -90`. Only ±45, ±22.5 and 0 are legal values, so the model fails to parse.

Nothing references the model, but Minecraft 1.21 **bulk-loads every `models/**/*.json` at
startup** to build the model list. One unparseable file is enough to produce the error, on
every launch, for every player.

**The fix** replaces it with Butchery's own already-valid sibling model,
`custom/ravager_carcas.json`, so the file parses. **There is no visual change in game** —
nothing ever referenced the broken model. What changes is that the log is clean.

## Fix 2 — Butchery `butchers_table` recipe ids

**Path:** `…/butchers_guide/en_us/entries/blocks/butchers_table.json`
**Symptom:** two dead recipe links on the Butchers Table page.

| Broken | Correct |
| --- | --- |
| `crimnsonbutcherstablerecipe` | `crimsonbutcherstablerecipe` |
| unnamespaced jungle recipe reference | `butchery:junglebutcherstablerecipe` |

The first is a plain typo — `crimnson` for `crimson`. The second is a recipe id missing its
namespace. Both resolve to nothing as shipped, so Patchouli renders nothing where a working
recipe should appear.

## Fix 3 — Butchery `dragon_scale` page type

**Path:** `…/butchers_guide/en_us/entries/resources/dragon_scale.json`
**Symptom:** the recipe shown on the page never displays.

The page is declared `patchouli:smithing`, but the recipes on it are shaped crafting recipes.
Patchouli looks for a smithing recipe, finds none, and renders an empty recipe.

**The fix** changes the page type to `patchouli:crafting`, which is what the content actually
is.

## Fix 4 — Iron's Spellbooks `late_game` recipe refs

**Path:** `…/iss_guide_book/en_us/entries/progression/late_game.json`
**Symptom:** two dead recipe links in the Late Game chapter.

| Broken | Correct |
| --- | --- |
| `cryomancer_helmet` | `cryomancer_helmet_crafting` |
| `pyromancer_helmet` | `pyromancer_helmet_crafting` |

Both point at item ids where a recipe id was meant. Repointed to the recipes that actually
exist.

## What the fixes are not

- **They do not add missing content.** Nothing is invented; a recipe reference is either
  already present in the mod or it is not.
- **They do not change balance.** No recipe, drop or stat is altered — only references to
  them.
- **They do not fix upstream.** If Butchery ships a dead recipe link, this pack papers over
  it locally and the next version of Butchery may fix it properly. If that happens the
  override becomes redundant, and it is dropped from the pack.
- **They are silent.** A working fix produces no log line. To confirm one applied, look for
  the error it would otherwise have caused.

## If a modpack already fixes these

If another pack in your instance already overrides the same files, load order decides which
wins. This pack is normally loaded late enough to take effect, but mixing two packs that fix
the same file is worth avoiding.