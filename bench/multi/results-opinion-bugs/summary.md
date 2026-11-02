| Model | Arm | Runs | Bugs fixed (mean) | Regressions (mean) | Design kept | Cost (mean) | Minutes (mean) | Turns (mean) | Output tokens (mean) | All tokens (mean) | Runs that fixed each bug |
|---|---|---|---|---|---|---|---|---|---|---|---|
| sonnet | starchy | 6 | 27.7 / 30 | 0.0 | 6 / 6 | $0.21 | 2.1 | 9 | 7k | 243k | M1:6 M2:4 M3:6 M4:6 M5:6 M6:6 M7:6 M8:6 M9:6 M10:6 M11:6 M12:6 M13:6 M14:5 M15:6 M16:6 M17:6 M18:6 M19:6 M20:6 M21:6 M22:6 M23:6 M24:1 M25:6 M26:5 M27:1 M28:6 M29:6 M30:6 |
| sonnet | control | 6 | 24.7 / 30 | 0.8 | 6 / 6 | $0.21 | 1.5 | 8 | 8k | 213k | M1:4 M2:0 M3:6 M4:6 M5:6 M6:3 M7:6 M8:6 M9:6 M10:6 M11:6 M12:6 M13:6 M14:6 M15:6 M16:6 M17:6 M18:6 M19:6 M20:6 M21:6 M22:6 M23:6 M24:2 M25:6 M26:0 M27:0 M28:6 M29:5 M30:2 |
| opus | starchy | 6 | 28.0 / 30 | 0.0 | 6 / 6 | $1.12 | 5.7 | 20 | 24k | 519k | M1:6 M2:6 M3:6 M4:6 M5:6 M6:6 M7:6 M8:6 M9:6 M10:6 M11:6 M12:6 M13:6 M14:0 M15:6 M16:6 M17:6 M18:6 M19:6 M20:6 M21:6 M22:6 M23:6 M24:6 M25:6 M26:6 M27:0 M28:6 M29:6 M30:6 |
| opus | control | 6 | 24.8 / 30 | 0.0 | 6 / 6 | $1.35 | 7.1 | 20 | 33k | 662k | M1:6 M2:4 M3:6 M4:3 M5:6 M6:5 M7:6 M8:6 M9:6 M10:6 M11:6 M12:6 M13:6 M14:0 M15:6 M16:6 M17:6 M18:6 M19:6 M20:6 M21:6 M22:6 M23:6 M24:6 M25:6 M26:0 M27:0 M28:6 M29:5 M30:0 |

| Run | Fixed | Regressions | Design | Cost | Min | Turns | Input | Output | Cache read | Cache write | starchy calls | Outside reads | Exit |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| opus-control-1 | 24 | 0 | kept | $1.23 | 7.1 | 19 | 0k | 30k | 510k | 67k | 0 | 0 | 0 |
| opus-control-2 | 25 | 0 | kept | $1.44 | 7.2 | 19 | 0k | 34k | 606k | 79k | 0 | 0 | 0 |
| opus-control-3 | 26 | 0 | kept | $1.22 | 6 | 20 | 0k | 30k | 551k | 64k | 0 | 0 | 0 |
| opus-control-4 | 26 | 0 | kept | $1.17 | 6.7 | 13 | 0k | 31k | 336k | 61k | 0 | 0 | 0 |
| opus-control-5 | 25 | 0 | kept | $1.70 | 8.3 | 25 | 0k | 40k | 815k | 91k | 0 | 0 | 0 |
| opus-control-6 | 23 | 0 | kept | $1.34 | 7.6 | 23 | 0k | 34k | 522k | 71k | 0 | 0 | 0 |
| opus-starchy-1 | 28 | 0 | kept | $1.22 | 5.9 | 30 | 0k | 25k | 463k | 80k | 8 | 0 | 0 |
| opus-starchy-2 | 28 | 0 | kept | $1.05 | 5.5 | 15 | 0k | 22k | 433k | 64k | 8 | 0 | 0 |
| opus-starchy-3 | 28 | 0 | kept | $1.04 | 5.3 | 13 | 0k | 23k | 360k | 62k | 6 | 0 | 0 |
| opus-starchy-4 | 28 | 0 | kept | $1.04 | 5.3 | 19 | 0k | 23k | 325k | 65k | 16 | 0 | 0 |
| opus-starchy-5 | 28 | 0 | kept | $1.21 | 5.9 | 20 | 0k | 27k | 490k | 71k | 6 | 0 | 0 |
| opus-starchy-6 | 28 | 0 | kept | $1.16 | 6.2 | 24 | 0k | 25k | 486k | 70k | 18 | 0 | 0 |
| sonnet-control-1 | 26 | 1 | kept | $0.21 | 1.4 | 7 | 0k | 7k | 131k | 31k | 0 | 0 | 0 |
| sonnet-control-2 | 24 | 1 | kept | $0.22 | 1.7 | 10 | 0k | 9k | 245k | 27k | 0 | 0 | 0 |
| sonnet-control-3 | 24 | 1 | kept | $0.21 | 1.6 | 11 | 0k | 8k | 229k | 26k | 0 | 0 | 0 |
| sonnet-control-4 | 24 | 1 | kept | $0.21 | 1.6 | 7 | 0k | 9k | 159k | 27k | 0 | 0 | 0 |
| sonnet-control-5 | 26 | 0 | kept | $0.18 | 1.3 | 6 | 0k | 7k | 120k | 24k | 0 | 0 | 0 |
| sonnet-control-6 | 24 | 1 | kept | $0.22 | 1.4 | 8 | 0k | 9k | 182k | 26k | 0 | 0 | 0 |
| sonnet-starchy-1 | 29 | 0 | kept | $0.23 | 2 | 8 | 0k | 7k | 176k | 35k | 7 | 0 | 0 |
| sonnet-starchy-2 | 28 | 0 | kept | $0.20 | 2 | 7 | 0k | 6k | 134k | 32k | 6 | 0 | 0 |
| sonnet-starchy-3 | 26 | 0 | kept | $0.18 | 2.1 | 8 | 0k | 7k | 170k | 24k | 7 | 0 | 0 |
| sonnet-starchy-4 | 28 | 0 | kept | $0.21 | 2.2 | 9 | 0k | 7k | 213k | 29k | 7 | 0 | 0 |
| sonnet-starchy-5 | 27 | 0 | kept | $0.24 | 2.5 | 13 | 0k | 8k | 352k | 30k | 11 | 0 | 0 |
| sonnet-starchy-6 | 28 | 0 | kept | $0.19 | 1.8 | 9 | 0k | 7k | 198k | 26k | 6 | 0 | 0 |
