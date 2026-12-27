# Beachwear Planner · ARA 4855

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4855/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4855/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Beachwear Planner logo">

**Local beachwear planner with goals, tasks, deadlines and on-device reminders.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Local beachwear planner with goals, tasks, deadlines and on-device reminders. The demo is offline and deterministic: same input, same output, every time.

- A fitting date becomes a weekly number: pieces left divided by atelier weeks. Adjust the pace, never the pressing or the rest day for hands and eyes.
- Swim fabric hates heat and chlorine left to sit: rinse in cool water after the sea, dry in shade, and check elastic stretch before the season starts.
- Progress is information, not pressure: a slower sewing week is data for the plan, and rest for hands and eyes comes before speed to the fitting.
- Everything stays on this device: export a local JSON backup you control; nothing about your wardrobe, body measurements or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:48550> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Planned beachwear pieces** = `22.0`
- **Already done** = `5.5`
- **Done per week** = `1.0`
- **Weeks in the plan** = `7.0`

Outputs:

- **Still to do**: `16.5`
- **Needed per week**: `2.36`
- **Projected by the deadline**: `12.5`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara4855 demo
Beachwear Planner
{"agent": "ara4855", "name": "Beachwear Planner", "inputs": [22.0, 5.5, 1.0, 7.0], "result": [16.5, 2.36, 12.5, 25.0]}
$ ./bin/ara4855 calculate 22.0 5.5 1.0 7.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara4855","port":48550}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your wardrobe and body measurements never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device, and body measurements stay on this device only. Respect pattern and design copyright; use commercial patterns under their licence. Swim fabric hates heat and chlorine left to sit: rinse in cool water after the sea, dry in shade, and check elastic stretch before the season starts.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (48xx · Fashion, Textiles & Clothing).
