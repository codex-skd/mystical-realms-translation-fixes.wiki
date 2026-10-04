# Credits and License

> Applies to every version of Mystical Realms Translation & Fixes.

## License

Mystical Realms Translation & Fixes is a **composite work**. It is not entirely original, and
it does not claim to be.

**Original contributions** — the Spanish translations authored for this pack, the four fixes
below, and the build scripts and documentation — are **All Rights Reserved**, © 2026
Stalking Dragons. See the `LICENSE` file in the repository.

**Derived content** — translations of other mods' display strings, guidebook prose, and the
four files copied from other mods — remains under **its respective author's licence**.
Translating a string does not transfer rights in it.

This distinction matters and is not a formality: the pack's translations live under 93 mod
namespaces, and those mods' text is theirs.

## Credits

Every mod whose content this pack touches keeps full credit for its own work, in-game and in
its own files. This pack claims none of it.

- **93 mods** — their display strings, translated. Catalogued namespace by namespace in `NOTICE`.
- **Apotheosis**, **Butchery**, **Iron's Spellbooks** — in-game guidebook content: 188 entries.
- **Better Villager Animations** — the villager dialogue strings, and the Spanish table in `assets/bettervillageranimations/dialogue/es_es.json`.
- **Xaero's World Map** — the `better_party_x_xaeros_world_map` namespace.
- **Butchery** — additionally the model file in fix 1 below.

Mystical Realms Translation & Fixes is not affiliated with, nor endorsed by, the authors of any
of these mods.

## The four copied files

These are the only files in the pack that are copies of an upstream file rather than a
translation of one. Each is an upstream file with a correction applied — which means the
unchanged portions are still that author's work, and are listed here accordingly.

| File | Upstream mod | Change |
| --- | --- | --- |
| `assets/butchery/models/custom/ravager_carcass.json` | Butchery | Replaced the orphan `ravager_carcass` model, which carries an illegal `-90°` element rotation, with Butchery's own already-valid `ravager_carcas.json` — verbatim, including its "Made with Blockbench" credit. Suppresses a model parse error at startup; no visual change. |
| `…/butchers_guide/en_us/entries/blocks/butchers_table.json` | Butchery | Recipe id typo `crimnsonbutcherstablerecipe` → `crimsonbutcherstablerecipe`; unnamespaced reference → `butchery:junglebutcherstablerecipe`. |
| `…/butchers_guide/en_us/entries/resources/dragon_scale.json` | Butchery | Page type `patchouli:smithing` → `patchouli:crafting`; the recipes on the page are shaped crafting recipes. |
| `…/iss_guide_book/en_us/entries/progression/late_game.json` | Iron's Spellbooks | Dangling refs `cryomancer_helmet` → `cryomancer_helmet_crafting`, `pyromancer_helmet` → `pyromancer_helmet_crafting`. |

The repository's `NOTICE` file is the authoritative version of this table.

## Upstream authors

Per-mod authorship and licence terms are those of the respective projects, not of this pack.
Nothing in this pack grants permission to redistribute any mod's own content beyond what that
mod's licence already allows, and nothing here overrides a mod's licence.

To reuse anything here, identify which part you are using and satisfy the licence that applies:

- **The translations and fixes** — All Rights Reserved, by Stalking Dragons.
- **Anything derived from a mod** — that mod's own licence and its author's terms.

## For upstream authors

If you are the author of a mod translated here and want a translation changed or removed, that
is entirely reasonable. Open an issue or send a patch and it will be actioned. Translations
belong to the community that made them, and keeping them accurate to your current wording is a
courtesy we are glad to extend.