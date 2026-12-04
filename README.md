# Bandit Kill Combos

A browser tool for **MapleStory Classic World** Bandits. It answers two questions: *which monsters can I kill with a mix of Steal, Double Stab and Savage Blow?* and *how much W.ATK or LUK do I need to one-shot a monster?*

Pick combos like `1S+1SB`, `2S+1SB` or `1S+2SB`, enter your build, and the tool simulates each combo against every monster. It shows the kill probability and ranks killable monsters by EXP per cast.

**Live site:** https://bluegreytiger.github.io/maplestory-bandit-kill-combos/

> Fan-made estimate. Probabilities come from a Monte Carlo simulation and are not a guarantee. Not affiliated with Nexon.

## Features

- Test any mix of Steal, Double Stab and Savage Blow casts (up to 4 of each, with a cap on total casts).
- A "What do I need to one-shot?" table that shows the lowest W.ATK, and separately the lowest LUK, that reaches your target kill chance against each monster, plus a recommended level based on editable per-level gains in LUK and accuracy (W.ATK is held fixed, since it depends on your gear).
- Kill probability for every monster and combo, with a configurable threshold (default 95%).
- "Best kill combo per monster" table: the cheapest combo that reaches your threshold (fewest casts, then lowest MP), with separate Casts, MP, EXP/cast and EXP/MP columns.
- A sort box to rank monsters by EXP per cast, EXP per MP, EXP per kill or level.
- Choose whether Steal or Savage Blow goes first, so Steal's Attack Power buff can help the Savage Blow after a successful steal.
- Hide bosses and quest or test variants, or show only killable monsters.
- Your inputs are saved in your browser (localStorage).
- "What if I had better gear?" comparison: enter changes to W.ATK, LUK, DEX, STR or accuracy and see which monsters become killable or need fewer casts.
- Results grouped by the number of casts needed to kill (1 cast, 2 casts, and so on), with a toggle to turn grouping off.
- Save named builds in your browser and copy a share link that restores your build for anyone who opens it.
- Phone-friendly tables: a frozen monster-name column, and only the key columns on small screens (with a toggle for the rest).
- Static files only. No build step and no dependencies.

## How to use

1. Enter your level, total LUK, STR and DEX, accuracy (from your stat window), total W.ATK, crit rate, crit damage and any other Attack Power buff.
2. Enter your Dagger Mastery, Steal, Double Stab and Savage Blow skill levels. Enter 0 for any skill you have not learned and it is left out.
3. Set the maximum number of Steal and Savage Blow casts to test, and your kill probability threshold.
4. Read the table. Green cells reach your threshold and yellow cells are at least 50%.

Notes on the inputs:

- **Crit rate** is the final value. Dagger Mastery adds +1% crit rate per skill level, so include it.
- **Crit damage** uses 150 for 1.5x and 200 for 2x.
- **Total W.ATK** is equipment only. Attack Power from buffs goes in its own field.
- The per-hit damage range shown under the build inputs should match your in-game range for the same stats. If it does not, check your inputs.

## How it works

Each trial simulates the casts in order. Every hit rolls to hit or miss, then rolls damage:

```
S = skill damage / 100
M = (mastery level / 10 + 0.1) * 0.7
B = rand(0.8, 1.0)
Q = rand(LUK * M, LUK)
raw = S * W.ATK * (B + (Q * WepMult + STR + DEX) / 100 + AttackPower / 50)
hit = trunc(raw * 100 / (DEF + 100) * levelScale * crit), clamped to 1..99,999
```

- **Weapon multipliers (dagger):** Steal swings at 1.0. Savage Blow and Double Stab stab at 2.0. MeowDB notes the live action for Double Stab and Savage Blow is not fully confirmed.
- **Dagger Mastery:** skill level converts to mastery level 1 at skill levels 1 to 3, then floor(level / 2), so level 20 gives mastery level 10.
- **Accuracy:** the value you enter from your stat window. When a what-if change or a level-up changes LUK, DEX or level, accuracy is adjusted with the Thief formula, `floor((1.2 x DEX + 2 x Level + 0.6 x LUK) / 4 + 15)`.
- **Hit chance:** based on that accuracy against the monster's avoid, with a level-gap penalty on accuracy.
- **Level scale:** damage against higher-level monsters is reduced.
- **Steal:** hits one target. On a successful steal it grants Attack Power for later casts. Steal chance, damage, MP and Attack Power are read from the skill level tables.
- **Savage Blow:** 4, 5 or 6 hits depending on skill level.
- **Double Stab:** 2 hits on one target, 80% damage at level 1 up to 160% at level 20.

A combo counts as a kill if total damage reaches the monster's HP.

## Limitations

- Recommended level is a rough guide. It assumes the per-level gains you enter (defaults: +5 LUK and +1.25 accuracy per level, with W.ATK held fixed) and searches up to 70 levels ahead.
- Accuracy is the value you enter. In the what-if and recommended-level calculations it is adjusted by the Thief formula when LUK, DEX or level change.
- Share links work on the GitHub Pages site. They store your build in the link after a `#`.
- Poison, burn and other damage over time are not modeled.
- Attack speed, MP running out, Steal's stun and other players' damage are not modeled.
- The Steal Attack Power buff is assumed to apply only to casts after a successful steal.
- The built-in monster list has about 90 entries. Orbis, El Nath, Ludibrium and some event monsters are missing.
- Monsters start at full HP with no healing.
- Skill values and monster stats can change with game patches.

## Updating the monster list

Monsters live in their own file, `monsters.js`, so you can update them without touching the app code. Each row is:

```js
[name, level, HP, physicalDEF, avoid, EXP, flag]
```

`flag` is optional: `1` marks a boss and `2` marks a quest or test variant. Add or edit rows, commit, and the site updates.

## Discord and social previews

`index.html` has Open Graph tags and `og-image.png` (1200x630) is the preview image. In the `<head>` of `index.html`, replace `bluegreytiger` and `maplestory-bandit-kill-combos` in the `og:url` and `og:image` lines with your own. Discord needs those to be full public URLs. After changing the tags, Discord may cache the old preview for a while, so test with a fresh link such as `https://<your-username>.github.io/<repo>/?v=2`.

## Hosting on GitHub Pages

1. Put `index.html`, `monsters.js`, `og-image.png`, `README.md` and `LICENSE` in the root of a repository.
2. Open Settings, then Pages.
3. Set Source to "Deploy from a branch", choose `main` and `/ (root)`, and save.
4. The site goes live at `https://bluegreytiger.github.io/maplestory-bandit-kill-combos/` after a minute or two.

To run it locally, open `index.html` in a browser.

## Data and credits

- Damage and hit formulas: [MeowDB damage guide](https://meowdb.com/msclassic/guides/explaining-the-damage-formula) and the OSMS Data Explorer formulas page.
- Skill values: MeowDB skill pages for [Steal](https://meowdb.com/msclassic/skills/bandit/steal), [Double Stab](https://meowdb.com/msclassic/skills/thief/double-stab), [Savage Blow](https://meowdb.com/msclassic/skills/bandit/savage-blow) and [Dagger Mastery](https://meowdb.com/msclassic/skills/bandit/dagger-mastery).
- Monster stats: [MeowDB monster database](https://meowdb.com/msclassic/monsters).
- Inspired by the [Classic Maple Hits-to-Kill Calculator](https://gcmhtk.com/en).

MapleStory is a trademark of Nexon. This project is an unofficial fan tool and is not affiliated with or endorsed by Nexon, MeowDB or OSMS Data Explorer.

## License

MIT. See [LICENSE](LICENSE).
