# Pachetron

**Pachetron** is a UCI chess engine written in C++ by Juan Manuel Pache Marconell (Teruel, Spain), developed since May 2026.
Original search, original NNUE evaluation (PNNUE16 format, 768 hidden neurons, own trainer and data pipeline),
hand-crafted classical evaluation as fallback, Syzygy tablebases (Fathom), Lazy SMP and pondering.

- Windows x64 binary, AVX2 required. **The network is embedded in the executable**: nothing else to configure.
- Author: Juan Manuel Pache Marconell · GitHub: [jumapama](https://github.com/jumapama)

## Download

**Pachetron 1.0** (27 November 2026) → [Releases](https://github.com/jumapama/pachetron/releases)

## Strength (author's measurements, 1 thread)

cutechess-cli, 1 thread, Hash 128, no tablebases, paired openings.

| Opponent | Time control | Games | Elo diff |
|---|---|---|---|
| Deep Shredder 14 (CCRL Blitz ≈ 3570) | 10+0.1, UHO book | 1000 | −35 ±12 |
| Stockfish 8 | 10+0.1 (October 2026, previous net) | 1000+ | ≈ +90 |
| HIARCS 15.4 | 2 min/game (September 2026) | 75 | ≈ +90 |

Estimated **≈ 3530–3540 on the CCRL Blitz scale**. Independent testing is welcome and will replace these numbers.

## Origin and similarity

Search, move generation, classical evaluation, network format and training pipeline are original work; nothing is copied
from any engine. For the NNUE, the very first corpus (~240M positions, about 15 % of the current 1.65B) was labelled
with Stockfish 18 as teacher; every later generation is self-played and self-labelled by Pachetron.

[sim03](https://github.com/FireFather/sim03) (Don Dailey's similarity tester, 100 ms, 36-engine reference matrix):

| Evaluation | Highest agreement | vs Stockfish 15 | Reading |
|---|---|---|---|
| Classical (same search) | 49.6 % (Berserk) | 43.9 % | unrelated to any engine |
| NNUE 1.0 | 59.2 % (Stockfish 15) | 59.2 % | teacher influence in the evaluation |

Independent NNUE engines sit at 53–55 % vs Stockfish 15 in that matrix, Stockfish derivatives at 60–65 %.
The number is published with every release; the goal is to drive it down with Pachetron's own lineage
(self-labelling at 100K nodes, own endgame generation). Full report: [docs/similarity.md](docs/similarity.md).

Development used AI-assisted coding tools (Anthropic Claude and OpenAI models) for implementation and analysis;
design, data generation, training, testing and every decision are the author's.

## UCI options

| Option | Default | Notes |
|---|---|---|
| `Threads` | 1 | Lazy SMP |
| `Hash` | 64 | MB |
| `UseNNUE` | true | false = classical evaluation (same search) |
| `MateNetGuard` | true | mate-finding guard: with ≤12 pieces and a cornered king, pruning is relaxed so long mates are found |
| `SyzygyPath` | `<empty>` | 5/6-piece tablebases |
| `Syzygy50MoveRule` | true | |
| `Ponder` | false | |
| `Move Overhead` | 30 | ms |

The network is embedded; `EvalFile` (hidden) can still point to another `.pnnue`. The tuning parameters are hidden but accepted; set the environment variable `PACHETRON_DEV=1` to list them.

## Also in progress

A GUI for UCI engines (Qt, desktop and Android) with Pachetron built in.

## Licence

Pachetron is © 2026 Juan Manuel Pache Marconell. Free for personal and non-commercial use, including engine
testing and rating lists. Redistribution of modified binaries, commercial use and reverse engineering are not
permitted without written permission. Provided as is, without warranty. Syzygy probing uses Fathom (MIT licence).

## Changelog

- **1.0** (2026-11-27): first public release. Net V17 (768 neurons, 1.65B positions), NPS1 search speed-ups, TM14 time management, embedded network.
