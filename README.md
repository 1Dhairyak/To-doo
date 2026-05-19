# Todō ✦ Beautiful To-Do List

A polished, single-file to-do app built in plain HTML, CSS, and JavaScript — no frameworks, no dependencies, no build step.

---

## ✨ Features

- **Add tasks** — type and hit Enter or click `+`
- **Category tags** — Work / Personal / Study / Urgent / Other
- **Filter tabs** — All · Active · Completed
- **SVG progress ring** — animated `% done` in real time
- **Smooth delete** — 3-phase fly-away → collapse → re-render (no visual jump)
- **Web Audio sound effects** — synthesised via the Web Audio API (zero external files)
- **localStorage persistence** — tasks survive page reloads
- **Dark mode** — automatic via `prefers-color-scheme`

## 🔊 Sound Design

Every action has a unique synthesised sound — no audio files required:

| Action | Sound | Waveform |
|--------|-------|----------|
| Add task | Ascending 3-note chime (C → E → G) | Sine |
| Complete task | 4-note upward arpeggio | Triangle |
| Uncheck task | Descending 2-note | Sine |
| Delete task | Pitch-drop swoosh (320 Hz → 80 Hz) | Sawtooth |

## 🎨 Design System

| Token | Value |
|-------|-------|
| Primary accent | `#534AB7` |
| Font — display | Playfair Display 600 |
| Font — body | DM Sans 300/400/500 |
| Spring easing | `cubic-bezier(0.34, 1.56, 0.64, 1)` |
| Border radius | `10px` |

## 🚀 Usage

Just open `todo.html` in any browser. No install. No npm. No server.

```bash
# Clone and open
git clone https://github.com/1Dhairyak/To-doo.git
cd To-doo
open todo.html   # macOS
# or double-click todo.html on Windows/Linux
```

## 🗂 File Structure

```
To-doo/
└── todo.html    # The entire app (~300 lines)
```

## 🛣 Roadmap

- [ ] Drag-and-drop reordering
- [ ] Due dates + overdue highlighting
- [ ] Sub-tasks / checklists
- [ ] Export as `.txt` / `.csv`
- [ ] PWA manifest + service worker

---

Built with ♥ by [Dhairya](https://github.com/1Dhairyak)
