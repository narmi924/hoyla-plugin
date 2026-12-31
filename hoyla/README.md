# Hoyla for Claude and Codex

[Hoyla](https://hoyla.homes) turns a floor plan into a to-scale 3D home you can walk through. With this plugin, Claude or Codex works on it directly: it restyles rooms, paints a single wall, builds furniture the catalogue lacks, sets the lights and checks that everything fits. Each change shows on your open Hoyla page within about a second, and each one can be reverted.

It uses your existing Claude or ChatGPT subscription. No API key is needed.

## Install

Claude Code:

```
/plugin marketplace add narmi924/hoyla-plugin
/plugin install hoyla@hoyla
```

Then run `/mcp`, choose hoyla and select Authenticate.

Codex:

```
codex plugin marketplace add narmi924/hoyla-plugin
codex plugin add hoyla@hoyla
codex mcp login hoyla
```

Hoyla opens in your browser. Sign in or create an account, then choose Allow.

Claude desktop or claude.ai: in Settings, open Connectors and add a custom connector with `https://hoyla.homes/mcp`.

## Examples

If you have no home in Hoyla yet, describe yours and the agent lays one out. For an accurate model, add your floor plan at [hoyla.homes](https://hoyla.homes): a listing screenshot, a brochure page or a photo of a paper plan.

- My flat is about 70 m² with two bedrooms. Set it up, calm and warm.
- Make the living room wabi-sabi and paint the wall behind the sofa deep green.
- Show three clearly different directions for the living room, side by side.
- Add an upright piano with a bench.
- My parents are moving in. Work out what should change, and do it.
- The living room is dark at night. Fix the lighting and show me 8 pm.

## What it can do

|           |                                                                                                              |
| --------- | ------------------------------------------------------------------------------------------------------------ |
| Start     | A home from your floor plan, from a few sentences, or from a ready-made flat                                 |
| Style     | 112 styles from real projects, for the whole home or one room, with a side-by-side view from the same camera |
| Finishes  | Floors, walls, ceilings, doors, cabinets, fabrics and worktops in any colour; one wall on its own            |
| Furniture | Add, move, resize and re-seat; build a custom piece from parts when the catalogue has none                   |
| Light     | Every lamp's shape, colour temperature and brightness; real sun for your city, date and orientation          |
| Plan      | Open or close a wall, add doors and windows, rename rooms. Load-bearing walls cannot be changed              |
| Checks    | Clashes, walkways, light levels at desks and tables, sun hours, quantities for flooring and paint            |

Several changes land as one step that can be reverted at once.

## Your data

The plugin runs nothing on your computer. It holds one skill and the address of Hoyla's server, `https://hoyla.homes/mcp`, which the agent reaches after you sign in.

The agent can read and change the homes in your Hoyla account. It cannot see your password or payment details, delete a whole home, or invite people. You can disconnect it at any time in Hoyla. See the [privacy notice](https://hoyla.homes/privacy) and the [help page](https://hoyla.homes/help).
