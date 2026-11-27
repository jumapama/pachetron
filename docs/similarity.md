# Pachetron — sim03 similarity report

Date: 2026-11-27 · Tool: sim03 (Don Dailey similarity tester, v3), 100 ms/move, 1 thread · Engine: Pachetron build 2026-11-27 (NPS1) · Reference data: the 36 engines shipped with the FireFather/sim03 repository.

Two runs of the same binary: (A) classical evaluation (no NNUE loaded) and (B) NNUE pachetron_s768_v17_1656m (PNNUE16, 768) — same search in both.

## (B) NNUE evaluation — Pachetron vs every engine (move agreement, %)

| Engine | % |
|---|---|
| Stockfish 15 | 59.16 |
| Stockfish 14.1 | 58.59 |
| ShashChess 20.1 | 57.73 |
| Stockfish 13 | 57.64 |
| Eman 7.00 64-bit SSE2 | 56.96 |
| Stockfish 12 | 56.86 |
| Seer 2.5.0 | 56.29 |
| rofChade 3.0 BMI2 AVX2 | 55.94 |
| Nemorino 6.00 Patch 1 (AVX2/PEXT) | 54.26 |
| Rebel 15 | 53.93 |
| Koivisto 6.0 | 53.91 |
| RubiChess 2.2  NN-fb50f (bmi2) | 53.00 |
| Wasp 5.00 | 52.20 |
| Uralochka v3.37c | 51.29 |
| Igel 3.0.5 64 BMI2 AVX2 | 51.13 |
| Clover 3.1 | 50.89 |
| Minic 3.22 | 50.46 |
| Stockfish 10 | 49.99 |
| Stockfish 11 | 49.92 |
| Lc0 v0.28.0 | 49.39 |
| SugaR 1.6 64 POPCNT | 49.34 |
| Stockfish 9 | 48.92 |
| Stockfish 8 | 48.63 |
| Ethereal 13.07 | 48.52 |
| Berserk 4.6.0 | 48.09 |
| Ethereal 12.75 | 47.66 |
| Ethereal 11.50 (PEXT) | 46.47 |
| Komodo 13.02 64-bit  | 45.93 |
| Ethereal 10.55 (PEXT) | 45.75 |
| Fire 8.NN | 41.59 |
| Fire 8.2 | 40.12 |
| Fat Fritz (in lc0) | 39.84 |
| SlowChess Blitz 2.9 avx2 | 36.99 |
| Fire Zero x64 bmi2 | 28.89 |
| Tucano 8.00 | 24.54 |
| Mayhem 6.3 | 24.53 |

## (A) Classical evaluation (same search, no NNUE)

Highest agreement 49.6 % (Berserk 4.6.0); Stockfish 8–15 between 43.9 % and 49.4 % (lower with newer Stockfish); all other engines 42–49 %.

## Reference pairs in the same matrix

- Stockfish 13 / 14.1 / 15 among themselves: 60.7–64.3 %
- Stockfish derivatives: ShashChess 20.1 vs SF 14.1 64.7 %, vs SF 15 61.6 %; Eman 7.00 vs SF 13 63.9 %, vs SF 15 58.1 %
- Independent NNUE engines vs SF 15: Seer 2.5 55.3 %, rofChade 3.0 55.3 %, Koivisto 6.0 53.1 %, Nemorino 6 53.2 %, Berserk 4.6 48.2 %
- Stockfish 8 vs Stockfish 9: 59.6 %

## Reading

With the classical evaluation Pachetron agrees with every engine at 42–50 %: the search is unrelated to Stockfish or any listed engine. With the NNUE the agreement with recent Stockfish rises to 59.2 % (SF 15), above independent NNUE engines (53–55 %) and at the lower edge of known Stockfish derivatives (58–65 %). The reason is the evaluation, not the code: Pachetron's first training corpus (~240M positions) was labelled with Stockfish 18 as teacher, and later self-play generations were seeded from that corpus and labelled by networks descended from it. The knowledge is distilled from the teacher; the search, the network format (PNNUE16) and the training pipeline are original. Successive generations are now self-labelled by Pachetron itself (100K-node relabelling of hard positions, endgame datagen); this test is repeated at every release to track the drift away from the teacher.

## Lectura (ES)

Con eval clásica, 42-50 % con todos (búsqueda no relacionada). Con la NNUE, 59.2 % con SF 15: por encima de los NNUE independientes (53-55 %) y en el borde bajo de los derivados de SF (58-65 %). Es la evaluación, no el código: el corpus inicial se etiquetó con SF18 como profesor. El linaje propio (reetiquetado a 100K nodos, finales, datagen propio) debe ir bajando esta cifra en cada versión; se repite el sim en cada release.


Reproduce: `sim.exe -test E:/pachetron_v24a.exe 100` (net `pachetron.pnnue` next to the exe, or none for the classical run) then `sim.exe -matrix`.
