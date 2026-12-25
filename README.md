# one-theme

An animated theme for the Code tab of the Claude desktop app (and the mobile app). It draws a room around the conversation, printed in halftone dots: sepia in dark mode, cream in light mode. The middle stays empty for the chat. Each side scales so that it never covers it.

The theme comes with the room **onega** and lets you make your own by answering a few questions. You can keep several and switch between them.

![The onega room in dark mode](assets/preview-dark.png)

![The onega room in light mode](assets/preview-light.png)

## Install

From a Claude Code session:

```
/plugin install one-theme --marketplace SoyDonOnega/one-theme-claude
```

From a terminal:

```bash
claude plugin install one-theme --marketplace SoyDonOnega/one-theme-claude
```

Quit the app completely (Cmd+Q), open it again and start a new session in Code. The theme turns itself on in every session.

## Your room

Run `/one-theme:customize`. Claude asks you sixteen questions, draws each answer in the style of the room and saves it on your computer:

| Piece | Question |
| --- | --- |
| Lamp | Which lamp do you like? Paper, retro, design, chandelier or Tiffany |
| Painting | What is your favourite painting? |
| Window | What weather do you like? Rain, sun, snow, a starry night or a sunset |
| Sign | Tell me a motto (one or two short lines). The shape of the sign refers to it, like the fish of KEEP SWIMMING |
| Shelf, top | Where are you from? · A trip that marked you? · An object that defines you? |
| Shelf, 2nd | What do you collect? · What music do you listen to? · Which sport do you follow? |
| Shelf, 3rd | Favourite series or character? · How do you unwind at home? · What is your favourite drink? |
| Shelf, bottom | A memory with someone? · What do you like to read? · Your favourite food? |

Clawd at the desk and the arc lamp are always the same. If you skip a question, that piece stays as it is in the onega room.

## Commands

| Command | What it does |
| --- | --- |
| `/one-theme:customize` | Makes a new room (or redoes one you have) from your answers |
| `/one-theme <room>` | Shows that room, for example `/one-theme onega` |
| `/one-theme rooms` | Lists your rooms |
| `/one-theme off` | Hides the theme (it stays hidden in later sessions) |
| `/one-theme on` | Brings it back |

Use only one theme at a time.

## The onega room

- **Paper lamp** hanging from the ceiling, over a **painting** of a knight seen from behind on a crag, looking at a moving sea of clouds.
- **Shelves** on two metal ladders, with four boards:
  - Top: a Sargadelos figure from the Entroido series, an open book on a lectern that turns through Japanese prints in pixels and a Hoptimist that bounces.
  - Second: Smiskis, vinyl records and a toy Formula 1 car.
  - Third: an Eric Cartman plush, a turntable and an espresso machine.
  - Bottom: a photo-booth strip in a red frame, books and a steaming bowl of ramen.
- **"KEEP SWIMMING" neon sign** and a **window with night rain**.
- **Clawd** at the desk under a West Wing style arc lamp.

## Development

| What | Where | How to check it |
| --- | --- | --- |
| The plugin (the only part that is installed) | `plugin/` | `claude plugin validate plugin` |
| Tests of the rooms and the hooks | `plugin/tests/` | `claude plugin test plugin` |
| Visual comparison with reference images | `dev/visual.spec.ts`, `dev/baselines/` | `cd dev && npm install && npm run visual` |
| Previews for the README and the icon | `dev/previews.spec.ts` | `npm run previews` |

The reference images are made on a Mac with Chrome and depend on that machine. If you change the scene on purpose, make them again with `npm run visual:update`. The changes in each version are in [CHANGELOG.md](CHANGELOG.md).

## Credits

Based on [rainy-window](https://github.com/ishuagrawal/claude-code-themes) by Ishu Agrawal, under the MIT license (see LICENSE). The brands and characters in the onega room (Sargadelos, Hoptimist, Smiski, South Park) belong to their owners. They are drawn here only as a tribute.
