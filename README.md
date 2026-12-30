# Hoyla for Claude and Codex

[中文](README.zh-CN.md)

[Hoyla](https://hoyla.homes) turns a floor plan into a to-scale 3D home you can walk through. With this plugin, Claude or Codex designs in it for you: it restyles rooms, paints a single wall, builds furniture the catalogue does not have, sets the lights and checks that everything fits. Each change shows up on your open Hoyla page within a second, and you can undo it.

It runs on your own Claude or ChatGPT subscription. No API key.

## Install

Claude Code:

```
/plugin marketplace add narmi924/hoyla-plugin
/plugin install hoyla@hoyla
```

Then run `/mcp`, pick hoyla and choose Authenticate.

Codex:

```
codex plugin marketplace add narmi924/hoyla-plugin
codex plugin add hoyla@hoyla
codex mcp login hoyla
```

Either way Hoyla opens in your browser. Sign in, or create an account on that page with an email and a password, and choose Allow. That is the whole setup.

Claude desktop or claude.ai: Settings › Connectors › add a custom connector with `https://hoyla.homes/mcp`.

## Try

No home in Hoyla yet? Describe yours and it builds one to start from. For the real thing, drop your floor plan in at [hoyla.homes](https://hoyla.homes): a listing screenshot, a brochure page or a photo of a paper plan.

- My flat is about 70 m² with two bedrooms. Set it up and make it calm and warm.
- Make the living room wabi-sabi and paint the wall behind the sofa deep green.
- I can't decide. Show me three really different directions side by side.
- Add an upright piano with a bench.
- My parents are moving in. Work out what should change, and do it.
- The living room feels dark at night. Fix the lighting and show me 8 pm.

## What it can do

|           |                                                                                                              |
| --------- | ------------------------------------------------------------------------------------------------------------ |
| Start     | A home from your floor plan, from a few sentences, or from a ready-made flat                                 |
| Style     | 112 styles from real projects, for the whole home or one room, with a side-by-side view from the same camera |
| Finishes  | Floors, walls, ceilings, doors, cabinets, fabrics and worktops in any colour; one wall on its own            |
| Furniture | Add, move, resize and re-seat; build a custom piece from parts when the catalogue has none                   |
| Light     | Every lamp's shape, colour temperature and brightness; real sun for your city, date and orientation          |
| Plan      | Open or close a wall, add doors and windows, rename rooms. Load-bearing walls are refused                    |
| Checks    | Clashes, walkways, light levels at desks and tables, sun hours, quantities for flooring and paint            |

The agent sees the same picture you do, and several changes land as one step you can undo at once.

## Your data

The agent can read and change the homes in your Hoyla account and nothing else. It never sees your password. Disconnect it at any time inside Hoyla. See the [privacy notice](https://hoyla.homes/privacy).
