# Rural Work & Mutual Aid Curator · ARA 5984

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5984/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5984/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Rural Work & Mutual Aid Curator logo">

**Tool organizer by task.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Tool organizer by task. The demo is offline and deterministic: same input, same output, every time.

- Rank by the property you actually have: your soil, water, seasons and notes on this device beat any generic list, and farm data stays private.
- Mutual aid runs on reciprocity: days exchanged, tasks named and safety agreed before the work starts.
- Progress is information, not pressure: a slower field week is data for the plan, and the season sets the pace before any deadline. For animal, pest, health or emergency decisions, seek a qualified professional or emergency services.
- Everything stays on this device: export a local JSON backup you control; nothing about your property, animals, customers or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:59840> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Entries to rank (work crew tasks)** = `62.0`
- **Already ranked** = `15.5`
- **Ranked per week** = `2.0`
- **Weeks of curation** = `7.0`

Outputs:

- **Still to rank**: `46.5`
- **Needed per week**: `6.64`
- **Projected ranked**: `29.5`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara5984 demo
Rural Work & Mutual Aid Curator
{"agent": "ara5984", "name": "Rural Work & Mutual Aid Curator", "inputs": [62.0, 15.5, 2.0, 7.0], "result": [46.5, 6.64, 29.5, 25.0]}
$ ./bin/ara5984 calculate 62.0 15.5 2.0 7.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara5984","port":59840}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your property, crops, animals and notes never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device. It does not replace a qualified agronomist, veterinarian or emergency services, gives no personalized agronomic or veterinary recommendation and promises no yield or price. Animal handling, pests, health and emergencies are educational only. Mutual aid runs on reciprocity: days exchanged, tasks named and safety agreed before the work starts.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (59xx · Field, Agriculture & Rural Life).
