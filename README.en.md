# TimeTrial

[Japanese README](README.md)

An app to time drills, record the results, and celebrate them. The problems themselves come from store-bought drills or printouts — this app only handles the time attack: timing, records, and praise. It runs entirely in the browser with no server; records are stored in the browser (localStorage). Use the button at the top right to switch between Japanese and English (display only — saved data never changes).

**Try it: https://kurimob-cmd.github.io/TimeTrial/** (source: [index.html](index.html))

## How to use

1. Pick a player (up to 6; records are kept separately for each — siblings can each have their own)
2. Pick a drill (presets: 100-cell Addition / Subtraction / Multiplication; you can add your own drill names, e.g. the name of a store-bought workbook. Use the ✕ on a drill to delete it; you will be asked whether to delete its records too)
3. Press Start, do the drill, press Stop — the time is recorded automatically. Use Pause to take a break and Resume to continue; paused time is not counted
4. Beat your best and you get confetti, a fanfare, "○ sec faster than your best!", plus a stamp for every attempt
5. The Records screen shows best / last / average / tries per drill, a graph of the last 30 times with average and best lines, and the history, paged to fit your screen height so each page is visible without scrolling (entries can be deleted one by one; the Back button stays fixed at the top)

## How it works

- A single `index.html`. Players, drills, and records live in localStorage
- Sound effects are generated with WebAudio (no audio files)

Related apps: [CalcMaster](https://github.com/kurimob-cmd/CalcMaster) (arithmetic practice) / [KanjiMaster](https://github.com/kurimob-cmd/KanjiMaster) (kanji reading practice) / [DontPushTheButton](https://github.com/kurimob-cmd/DontPushTheButton)
