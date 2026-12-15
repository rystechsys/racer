# Sunset Rush

A fast, loud, arcade-style racing game that runs in the browser. You sit in the driver's seat and look over your own steering wheel down a desert highway at dusk. Dodge the traffic and drive as far as you can.

The whole game is one self-contained file, `index.html`. It has no build step, no dependencies and no assets to install.

## Features

- Pseudo-3D road drawn scanline by scanline on an HTML `<canvas>`
- Sunset sky, parallax mountains and red/white kerbs
- A cockpit view with a live steering wheel that turns with your input
- Nitro boost with a drainable and rechargeable meter, plus speed lines at high speed
- Random traffic in three lanes, with road curves that change as you drive
- Slower speed and screen shake when you leave the road
- Score and a best score saved in the browser (`localStorage`)
- Keyboard and touch controls, with a layout that adapts to any screen size

## How to play

Open `index.html` in any modern browser and press **Start engine**.

| Action | Keyboard | Touch |
| --- | --- | --- |
| Steer | `←` `→` or `A` `D` | Hold the left or right side of the screen |
| Nitro | `↑`, `W` or `Space` | Use two fingers |
| Brake | `↓` or `S` | n/a |
| Restart after a crash | `Enter` | Tap **Race again** |

### Rules

- Top speed is **100 km/h**, or **150 km/h** with nitro. Leaving the road caps you at 90 km/h.
- Your score grows with distance, and each car you pass adds a **+25** bonus.
- Hitting another car ends the run.

## Run it locally

```bash
git clone https://github.com/rystechsys/racer.git
cd racer
# open index.html in your browser, or serve it:
python -m http.server 8000   # then visit http://localhost:8000
```

## Project structure

```
.
├── index.html   # the entire game: markup, styles and JavaScript
├── CLAUDE.md    # guidance for Claude Code
└── README.md
```

## Tech

- Vanilla JavaScript and the Canvas 2D API
- Google Fonts: Russo One and Barlow (loaded from the web, so the first load needs a connection)

## Credits

Built with [Claude Code](https://claude.com/claude-code).

## Environment variables

None. The game has no configuration, secrets or backend.
