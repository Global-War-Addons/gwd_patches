Русский: [README.md](README.md)

<img src="https://raw.githubusercontent.com/Global-War-Addons/gwd_patches/main/catalog/icon.webp" width="112" align="right" alt="Patch rewards">

# gwd_patches — "Patch rewards"

**Global-War-Dev** · [Player guide](https://github.com/Global-War-Addons/gwd_patches/blob/main/catalog/description.en.md) · [Latest release](https://github.com/Global-War-Addons/gwd_patches/releases/latest)

In the launcher, open **Addons → Catalog**, or download `gwd_patches-<version>.zip` and install it from **Addons → Installed**.

Turn in other factions’ patches in batches of ten. Choose cash, medicine, food or ammo and earn reputation with the receiving faction.

Traders and leaders also offer orders for specific patches.

## Features

- **Turn-in dialog.** A trader or a leader (not an enemy, not wounded, not a zombie) offers "I want to turn in some
  patches" when you carry at least 10 patches of one other faction. Then:
  1. The NPC asks whose patches you hand in. The list has every faction you carry 10 patches or more of, with the
     count (whole tens) and how many are in the backpack. With two factions or more there is "All at once".
  2. **The patches of your own faction** (the one you play for, not the patch on the outfit) are never taken and are
     not listed.
  3. **By tens only.** 23 patches - 20 are handed in, 3 stay. Less than 10 - the faction is not listed.
  4. The NPC names the value of the batch and offers a reward of your choice: **money**, **medicine**, **food** or
     **ammo** (for your weapons in the pistol and rifle slots). The phrase shows the exact items; the rest of the sum is
     paid in money. Goods are worth more than money (`value_mult`).
  5. The more patches at once, the dearer each: +5% for every ten above the first, up to +50% (`[turnin]`).
- **Rules by relation class** (`configs\gwd_patches\gwd_patches.ltx`): the patch of the receiver's own faction
  ("the fallen"), of an ally, of a neutral, of an enemy of the receiver — each has its value and reputation. A field
  is looked up in `[<receiver>_class_<class>]` → `[class_<class>]` → `[<receiver>]` → `[default]`. Custom factions
  `faction_1..10` and any new ones fall back to `class_*` and `[default]`: no list to maintain. Patches the receiver
  gives nothing for (an ally's by default) are not listed.
- **Rewards** — the sections `[reward_medicine]`, `[reward_food]`, `[reward_ammo]`: what to pick from, how much of the
  goods one RU of the value buys, at most how many items at once.
- **Trader and leader.** The player picks the reward; a trader gives a little reputation, a leader the full one
  (`[role_trader]`, `[role_leader]`).
- **Reputation** is the goodwill of the receiver's faction (`change_goodwill`). Your personal reputation changes only
  with the option "Change personal reputation too" (off by default).
- **No limit.** Patches are turned in any number of times and in any amount - all the whole tens the player has (10, 20,
  30...); the more at once, the dearer each. The value of the receiver's own patch never exceeds its price.
- **Goods rewards** pay no kopecks: the rest of the value becomes one small item on top.
- **Rumor.** Turning in a faction's patches to its enemy may slightly worsen that faction's attitude to you (option).
- **Orders "bring N patches of X"** are regular tasks (PDA, time limit, fail/cancel): traders and leaders ask for the
  patches of another faction, the reward is doubled.
- **Trader bonus** — in ordinary trade he pays more for the patches of his faction's enemies (needs an engine build
  with the `trade_on_item_price` event; without it everything else works).

## Options (tab "Patches")

Turn-in and rewards, value and reputation multipliers (percent), trader bonus, rumor,
orders, personal reputation.

## Not in this addon

The drop of patches from killed NPCs of **custom** factions is a base fix (`death_manager.script`); without it only
patches found in caches or bought can be turned in. The PDA collection and the encyclopedia come in later versions.

## Install and compatibility

The addon folder is `gwd_patches` (the id equals the name). The state lives in `addons.state` (block `gwd_patches`);
the addon can be turned off at any time — the dialog and the orders disappear, the game does not crash. Balance is
tuned by a DLTX patch `mod_gwd_patches_<name>.ltx` to `gwd_patches\gwd_patches.ltx`.
