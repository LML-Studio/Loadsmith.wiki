# LoadSmith

**[Download LoadSmith 3.0.0 for WoW Forever](https://github.com/LML-Studio/LoadSmith/releases/download/v3.0.0/LoadSmith-3.0.0.zip)** · [Install or update](https://github.com/LML-Studio/Loadsmith/wiki/Installation) · [Release notes](https://github.com/LML-Studio/LoadSmith/releases/tag/v3.0.0)

Fill your bags for **Warplate of Burden** and open one slot at a time when loot drops. Extract the single `LoadSmith` folder into `_forever_/Interface/AddOns/` with the game closed. Start Forever and type **`/loadsmith`** or **`/lsm`**. [Switching from an older version?](https://github.com/LML-Studio/Loadsmith/wiki/Installation)

| To do this | Use this | What happens |
| --- | --- | --- |
| Occupy empty slots | **Fill** · `/lsm fill` | Splits one item at a time, with food and drink first. |
| Make room for loot | **Free 1** · `/lsm free` | Returns one tracked single to its original stack. Press three times for up to three slots. |
| Cancel further moves | **Stop** · `/lsm stop` | Clears the queue. A move already sent may still finish. |

> **In review · [Forge preview](https://github.com/LML-Studio/Loadsmith/wiki/Forge-preview)**
>
> Choose what to split, combine compatible stacks with Shift-click and see the armor ignite at zero free slots. The [draft pull request](https://github.com/LML-Studio/Loadsmith/pull/6) covers these new features. The published ZIP has the original controls.

![English simulation of the forge showing three free slots and the folded mode](https://raw.githubusercontent.com/LML-Studio/Loadsmith/main/docs/images/anatomy.png)

## Your first three slots

Try this out of combat, with an empty cursor. Start with exactly three empty general slots, no empty specialty slots and one eligible four-piece stack of food as your only splittable stack.

| Step | Food in those four slots | Free slots |
| --- | --- | ---: |
| Before Fill | `4` · empty · empty · empty | 3 |
| Fill finishes | `1` · `1` · `1` · `1` | 0 |
| First Free 1 confirmed | `2` · `1` · `1` · empty | 1 |
| Two more confirmed | `4` · empty · empty · empty | 3 |

This example shows quantities. The order of the returned singles can vary. Leave your bags alone while moves settle. **Free slots stay open** until you collect something, move items yourself or ask LoadSmith to fill again.

The fire at **0 FULL** means every measured slot is occupied. LoadSmith does not inspect your chest piece or verify a Strength bonus. If the forge reads **3 FREE** and **0 GENERAL**, all three openings are specialized. Hover over **Free 1** to see which type of slot it expects to open next.

## Field guide

| I want to… | Read |
| --- | --- |
| See the new gestures and animated forge in the preview | [Forge preview and demonstration](https://github.com/LML-Studio/Loadsmith/wiki/Forge-preview) |
| Choose keys, switch languages, shrink or hide the forge | [Controls and display](https://github.com/LML-Studio/Loadsmith/wiki/Controls) |
| Find out why a move stopped or a button is locked | [Troubleshooting](https://github.com/LML-Studio/Loadsmith/wiki/Troubleshooting) |
| Understand what can be split and merged | [Inventory and queue](https://github.com/LML-Studio/Loadsmith/wiki/Inventory) |
| Check build coverage or test the addon in game | [Compatibility and validation](https://github.com/LML-Studio/Loadsmith/wiki/Validation) |
| Read about the four fixes, recovery steps and proposed features | [Field notes](https://github.com/LML-Studio/Loadsmith/wiki/Field-notes) |

English is the default. Use `/loadsmith lang fr` for French or `/loadsmith lang en` for English.

**Developer** · Mini II - Forever - PvE · [Review an addon safely](https://github.com/LML-Studio/LoadSmith/blob/main/docs/Review.md) · [Source](https://github.com/LML-Studio/LoadSmith/tree/v3.0.0/LoadSmith) · [Issues](https://github.com/LML-Studio/LoadSmith/issues)
