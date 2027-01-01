# Vault Hunters mining speed, FAQ and altar items

A small, fan-made site for the Minecraft modpack [Vault Hunters](https://vaulthunters.gg/). It has three pages:

- **[Mining speed](https://lorenzostuij.github.io/vault-site/)**: how fast your tool breaks chests
- **[FAQ and commands](https://lorenzostuij.github.io/vault-site/faq.html)**: common questions and all admin commands, sorted by topic
- **[Altar items](https://lorenzostuij.github.io/vault-site/items.html)**: everything the Vault Altar can ask for, from common to rare

The mining speed page shows how fast your tool breaks chests, and how much more mining speed you need to break them faster.

> This is an unofficial fan project. It is not made by, affiliated with or endorsed by the Vault Hunters team, Mojang or Microsoft.

## How to use the mining speed page

1. In the game, hold the tool you want to check.
2. Press **H** to open the stats screen.
3. Find **Mining Speed** in the list on the right. Press the star next to it to pin it to the top.
4. Type that number into the page.

The page then shows the break time for each chest and how much speed you need for the next step.

## What's on the mining speed page

- **Break times** for wooden, living, ornate and gilded chests, strongboxes and barrels
- **Simple targets** if you don't want to read the full table
- **A word list** that explains terms such as breakpoint, instant, airborne and affinity
- **The full breakpoint table**, which you can save as an SVG or PNG image
- **Instant break speeds** for ores, chests and other blocks, on the ground and in the air

## FAQ and commands

Pick a topic such as Altar, Difficulty or Death and restore, or search for a word like "died". Every command has a copy button. The commands are for server admins and have not all been tested in the game, so try them on a test world first.

You can link straight to a topic, for example [faq.html#altar](https://lorenzostuij.github.io/vault-site/faq.html#altar).

## Altar items

Filter by vault level or kind of item, and click an item for its amount and chance at each level.

- The values come from the modpack's altar settings file. Servers and other versions can differ.
- Amounts are base amounts. The altar changes them with your level, so you can see other numbers in the game.
- Chances are within one kind of item, not for a whole recipe.
- The rarity names are made up for this site, based on the weights in the file.

## How the break times work

Minecraft counts time in ticks of 0.05 seconds, so break times go down in steps. The speed where you reach the next step is called a breakpoint. Speed between two breakpoints makes no difference to that block.

```
ticks to break = block total / mining speed, rounded up
time in seconds = ticks x 0.05
```

| Block | Block total (speed to break instantly on the ground) |
|---|---|
| Wooden chest | 750 |
| Strongbox | 937.5 |
| Dungeon barrel | 1125 |

Mining in the air is five times slower, so it needs five times the speed.

### Good to know

- The original breakpoints were for the **+ Mining Speed** line on a tool, with max Haste talents and Efficiency V. This page converts them to the **total** on the stats screen. That conversion is calculated and may be slightly off.
- The 0.35s row was missing from the original table and is calculated.
- You need the right affinity on your tool for the times to count.
- Game updates can change these values.

## Where the information comes from

- Players in the Vault Hunters Discord server
- The [Vault Hunters Official Wiki](https://wiki.vaulthunters.gg/)
- Information shared by the developers
- The modpack's altar settings file
- My own gameplay experience

Thanks to **Masuary** for the original chest breakpoints.

## Made with AI

This site and its code were created with Claude, an AI model by Anthropic (Claude Opus 5.6), based on my ideas, screenshots and feedback. AI can make mistakes, so check a value in the game if it matters to you.

## Found a mistake?

Please [open an issue](https://github.com/Lorenzostuij/vault-site/issues) and say which page it is on and what you saw in the game. For break times, add your mining speed and the block.

## Technical details

The site is plain HTML, CSS and JavaScript with no build step: `index.html`, `faq.html` and `items.html`, plus `items.png` with the altar pictures. Download all four into one folder and open `index.html` to use it on your own computer. The site has no accounts, ads or tracking code. It loads its fonts from Google Fonts.

## Credits and rights

Chest images come from the Vault Hunters Official Wiki. Altar item pictures are © Mojang, from Minecraft. Vault Hunters, Minecraft and their names, images and other assets belong to their respective owners. If you own something used here and want it removed, please open an issue.
