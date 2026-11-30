# Packs

Five packs are generated, each read from git at a pinned commit and each keeping its own artwork licence.

## The pinned packs

| Pack | Repository | Commit | Sets (default first) | Icons | Artwork licence |
|---|---|---|---|---:|---|
| `tabler` | `ichava/icon-sets-tabler` | `eddbd69f` | `outline`, `filled` | 6,257 | MIT |
| `flag` | `ichava/icon-sets-flag` | `5acfe40c` | `4x3`, `1x1` | 542 | MIT |
| `twemoji` | `ichava/icon-sets-twemoji` | `b0d686fb` | `twemoji` | 3,435 | CC-BY-4.0 |
| `openmoji` | `ichava/icon-sets-openmoji` | `4c06bb6e` | `openmoji-color`, `openmoji-black` | 8,568 | CC-BY-SA-4.0 |
| `healthicons` | `ichava/icon-sets-healthicons` | `b3b36f4f` | `outline`, `filled`, `outline-24px`, `filled-24px` | 2,128 | CC0-1.0 |

Counts are measured at those commits on 2026-11-05 (Health Icons on 2026-11-30): 20,930 icons in all. `packs.json` holds the full SHAs.

- **`twemoji` is Twemoji only**, as `icon-sets-twemoji` itself is since icon-sets-twemoji#99, which
  moved the two OpenMoji sets to `icon-sets-openmoji`.
- **`openmoji` includes `uncategorised/`**, the OpenMoji extras the Unicode taxonomy does not name,
  511 per set at `4c06bb6e`, under their upstream file names.
- **Not generated:** the private packs. A public package cannot ship them.

## Export names

The rule is the same in every pack: `Icon` + the name in PascalCase + the set when it is not the
default. Emoji sets nest one category directory deep, which is not part of the name.

| Source file | Export |
|---|---|
| `flag` `4x3/ke.svg` | `IconKe` |
| `flag` `1x1/ke.svg` | `IconKe1x1` |
| `twemoji` `twemoji/smileys-emotion/grinning-face.svg` | `IconGrinningFace` |
| `openmoji` `openmoji-black/travel-places/rainbow.svg` | `IconRainbowOpenmojiBlack` |
| `healthicons` `outline-24px/blood/blood-a-n.svg` | `IconBloodANOutline24px` |

```tsx
import { IconKe } from '@ichava/js-icon-components/react/flag';
import { IconGrinningFace } from '@ichava/js-icon-components/react/twemoji';

<IconKe size={32} title="Kenya" />
<IconGrinningFace size={24} />
```

Multi-colour artwork keeps its own colours: `color` and `strokeWidth` only change what the source
paints with `currentColor` or strokes from the root, which flags and colour emoji do not.

## Attribution travels with the artwork

The generator's code is MIT. The artwork is not relicensed: each pack lists the files that must go
with it, read at the pinned commit, and the build copies them beside every flavour:

```text
dist/data/openmoji/ATTRIBUTION.md   dist/data/openmoji/LICENSE
dist/react/openmoji/ATTRIBUTION.md  dist/react/openmoji/LICENSE
dist/vue/openmoji/…  dist/svelte/openmoji/…  dist/wc/openmoji/…
```

Every generated module also opens with a legal comment, which bundlers keep:

```js
/*! openmoji artwork: CC-BY-SA-4.0. Attribution and licence: ../openmoji/ATTRIBUTION.md, ../openmoji/LICENSE.txt */
```

**If you ship Twemoji or OpenMoji icons, you take on their licence.** CC-BY 4.0 asks for credit
and a link to the licence; CC-BY-SA 4.0 also asks that adapted artwork is shared under the same
licence. Each `ATTRIBUTION.md` gives the credit line its upstream asks for. `dist/manifest.json`
lists each pack's `licence` and every attribution file.

## Ids are prefixed per icon

Inline SVGs share the page's id space. Every OpenMoji icon defines `id="color"` and `id="line"`,
so without prefixing, the second icon on a page paints from the first one's definitions. Every
`id` is rewritten to `<pack>_<set>_<name>_<id>`, along with every reference to it: `url(#…)`,
`href` and `xlink:href`, and the ARIA id-list attributes. The prefix depends only on the pack, set
and name, so it is the same in every flavour and every build. The same icon rendered twice still
repeats its ids, harmlessly: both copies define the same content.

## Adding a pack

Add an entry to `packs.json`: `id`, `repository`, a full commit `ref`, `path`, `sets`,
`defaultSet`, `kind`, `minIcons` and the artwork `licence` as an SPDX expression, plus
`categories: true` when sets nest a category directory, and `themeVariants: { "dark": "-dark" }`
when a pack ships theme twins (`scene-dark.svg` beside `scene.svg`), which then fold into their
light item as `variants.dark`. Then add its measured count to `tests/generate.test.ts`.

The attribution files are found by convention at the pinned commit: the pack's `ATTRIBUTION.md`
and every file under `resources/assets/svg/licenses/`. A pack can rename its licence text without
an edit here. Give an `attribution` list only for a pack that needs something else; each entry must
name a file at `ref`, or the build fails. A CC-BY or CC-BY-SA pack with no attribution files, or
two files that would share a basename in `dist/`, is refused.

---

[← Docs index](../README.md#documentation)
