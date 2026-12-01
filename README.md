# Relievo Remote

**Your CAD and BIM agent, in your pocket.** A phone app and a small laptop hub that let you watch and steer Relievo
while you're away from the desk: see the screen, open Revit, follow what the agent is doing, and get told when a
dialog has stopped it.

Android app · laptop Hub · Rust engine &nbsp;|&nbsp; **running on my own devices, not released yet** &nbsp;|&nbsp; closed source

<!-- HERO GIF: phone → "open revit 2025" → laptop screen live on the phone → agent works → before/after stills, 15 s -->

---

## Why it exists

A long Revit job runs for an hour. A Save dialog appears at minute five and the whole job waits for someone who is
in a meeting. Remote is the fix: the phone knows, shows you the screen, and lets you answer.

## How it fits together

```mermaid
flowchart LR
  PH["Android app<br/>Home · Ask · live screen"] <--> EN["Rust engine<br/>link, video, input"]
  EN <--> HUB["Laptop Hub (.NET)<br/>opens programs · reads chats · notices"]
  HUB <--> RL["Relievo in Revit · AutoCAD · Rhino · Tekla"]
```

## What works today

| Feature | What you get |
|---|---|
| **Live screen** | the laptop's screen on the phone, with touch; it starts from the tap and keeps the phone awake on the pocket link |
| **Open a program** | "open revit 2025" typed on the phone runs on the laptop with no AI and no tokens |
| **Ask tab** | the agent's chat for the program you picked, on the phone |
| **Streamer mode** | the live screen and the laptop's chat side by side |
| **Before / after** | two stills for every step the agent takes, read-only, 0 tokens |
| **Notices** | a bell when a program is waiting on a box on the laptop, with a count over the live picture |
| **Phone tools** | 15 tools; the screen is handed to one AI at a time, with an injection guard and undo |

**Not yet:** push alerts end to end, "open all", and the public release.

## Built carefully

- the engine restarts itself if it stops, and says which build is running
- honest labels: an unbuilt part says *Coming soon* instead of pretending
- every step of a chat's journey to the phone is logged, so a delay can be found, not guessed
- 211 commits, tests on the app, the engine and the Hub

## Part of Relievo

Remote follows the agent in [Revit](https://github.com/arjun558064-cpu/relievo-revit),
[AutoCAD](https://github.com/arjun558064-cpu/relievo-autocad), [Rhino](https://github.com/arjun558064-cpu/relievo-rhino)
and [Tekla](https://github.com/arjun558064-cpu/relievo-tekla).

---

© 2026 T.D. Arjun. All rights reserved. This repository holds documentation only; the source is private.
Built by [T.D. Arjun](https://github.com/arjun558064-cpu).
