# ActRaiser - Arcade Mode v1.0

By RetchERezzed

> An action-only hack for ActRaiser (USA) on SNES. Skips town building, restores normal enemy difficulty, adds progressive health and magic rewards, and supports L/R spell switching. Preserves the regular game.

**[Download the latest version](https://github.com/RetchERez/ActRaiser-Arcade-Mode/releases/latest)**

The original action stages without town building, with normal USA enemy

stats and progressively earned health and magic.

## Features

Arcade Mode Available Immediately

ARCADE MODE is always visible at the title menu, including before moving

the cursor. With fresh SRAM, press Down once from NEW GAME to select it,

then press Start.

Action-Only Campaign

Skip the town-building segments and play the original action stages in

order, followed by Death Heim and the native Professional ending route.

Normal USA Difficulty

Remove Professional's conditional enemy HP and attack increases and its

final-boss attack increase. Keep original level layouts, enemy behavior,

movement, physics, art, music, and native spell effects.

Gradual Health and Magic Progression

Earn maximum HP, starting scroll stock, and spells as you advance through

the acts. This fixed reward curve replaces town population and offerings;

vanilla health otherwise depends on how the towns develop.

L/R Spell Selection

L selects the previous learned spell; R selects the next. Selection wraps

through only the spells you have unlocked, and the HUD shows your choice.

A or X casts the equipped spell. A newly learned spell is auto-equipped;

otherwise your choice is retained between acts.

Consumable Scrolls and Original Pickups

Each cast uses one scroll. Original stage scroll and sword pickups remain.

Starting scroll stock refreshes at each new act. Eight is the final base

stock, not a new inventory cap; pickups can add to the working stock.

Scrolls do not refill between individual Death Heim bosses. Native

boss-rush recovery rules remain.

Ready for the Boss Rush

Reach Death Heim with 24 maximum HP, eight starting scrolls, and all four

spells available. Earlier spells stay unlocked when you learn a new one.

Current-Act Retries

Each new act starts with full health and three lives. Exhausting lives

retries the current act with its starting allowances and clears sword

power. Native ordinary respawn behavior remains. Death Heim retains its

native cleared-boss progress on a retry.

Regular Game Retained

NEW GAME retains the full regular game with town building and its normal

reward progression. CONTINUE remains available with a valid regular-game

save. Arcade Mode does not add a save system.

## Progression

```text
Act             Max HP    Starting scrolls    Newly learned spell
Fillmore I         8              0            -
Fillmore II       10              1            Magical Fire
Bloodpool I       12              2            -
Bloodpool II      14              3            Magical Stardust
Kasandora I       14              3            -
Kasandora II      16              4            -
Aitos I           16              5            -
Aitos II          18              6            -
Marahna I         18              6            -
Marahna II        20              7            Magical Aura
Northwall I       20              7            -
Northwall II      22              8            Magical Light
Death Heim        24              8            All four available
```

## ROM Information

Base game: ActRaiser (USA), SNES

ROM size: 1,048,576 bytes, without a copier header

Clean base CRC32: EAC3358D

Patched ROM CRC32: AB6E898C

## Installation

Apply the included IPS patch to a clean copy of ActRaiser (USA) using an

IPS-compatible patcher. If your dump has a 512-byte copier header, remove it

first. Apply only this patch to that copy; do not combine the two patches.

The original game ROM is not included.

## Special Thanks

Mr. Elaine Marley

## Legal

Patch only. You need your own copy of the game; no ROM is included. See [LEGAL.md](LEGAL.md).

\*AI-Directed by Retch
