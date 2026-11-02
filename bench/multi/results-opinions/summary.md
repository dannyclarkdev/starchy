| Model | Arm | Runs | Bugs fixed (mean) | Regressions (mean) | Design kept | Cost (mean) | Minutes (mean) | Turns (mean) | Output tokens (mean) | All tokens (mean) | Runs that fixed each bug |
|---|---|---|---|---|---|---|---|---|---|---|---|
| sonnet | starchy | 6 | 24.2 / 25 | 0.0 | 6 / 6 | $0.19 | 2.0 | 11 | 6k | 266k | M1:6 M2:6 M3:6 M4:6 M5:6 M6:6 M7:6 M8:6 M9:6 M10:6 M11:6 M12:6 M13:6 M14:6 M15:6 M16:6 M17:6 M18:6 M19:6 M20:6 M21:6 M22:6 M23:6 M24:1 M25:6 |
| opus | starchy | 6 | 23.3 / 25 | 0.0 | 6 / 6 | $0.69 | 3.4 | 16 | 14k | 460k | M1:6 M2:3 M3:6 M4:6 M5:6 M6:6 M7:6 M8:6 M9:6 M10:6 M11:6 M12:6 M13:6 M14:4 M15:6 M16:6 M17:6 M18:6 M19:6 M20:6 M21:6 M22:6 M23:6 M24:1 M25:6 |

| Run | Fixed | Regressions | Design | Cost | Min | Turns | Input | Output | Cache read | Cache write | starchy calls | Outside reads | Exit |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| opus-starchy-1 | 24 | 0 | kept | $0.64 | 3.2 | 13 | 0k | 12k | 284k | 42k | 10 | 0 | 0 |
| opus-starchy-2 | 23 | 0 | kept | $0.70 | 3.3 | 20 | 0k | 12k | 471k | 45k | 12 | 0 | 0 |
| opus-starchy-3 | 23 | 0 | kept | $0.61 | 3.3 | 12 | 0k | 13k | 275k | 36k | 8 | 0 | 0 |
| opus-starchy-4 | 25 | 0 | kept | $0.76 | 3.7 | 19 | 0k | 16k | 512k | 43k | 10 | 0 | 0 |
| opus-starchy-5 | 22 | 0 | kept | $0.70 | 3.3 | 15 | 0k | 14k | 403k | 43k | 11 | 0 | 0 |
| opus-starchy-6 | 23 | 0 | kept | $0.71 | 3.3 | 18 | 0k | 14k | 486k | 41k | 12 | 0 | 0 |
| sonnet-starchy-1 | 25 | 0 | kept | $0.15 | 1.6 | 7 | 0k | 5k | 138k | 23k | 5 | 0 | 0 |
| sonnet-starchy-2 | 24 | 0 | kept | $0.20 | 2.1 | 11 | 0k | 6k | 239k | 31k | 7 | 0 | 0 |
| sonnet-starchy-3 | 24 | 0 | kept | $0.20 | 2.1 | 12 | 0k | 6k | 260k | 27k | 8 | 0 | 0 |
| sonnet-starchy-4 | 24 | 0 | kept | $0.21 | 2.3 | 11 | 0k | 7k | 270k | 28k | 7 | 0 | 0 |
| sonnet-starchy-5 | 24 | 0 | kept | $0.20 | 2.1 | 13 | 0k | 7k | 233k | 27k | 7 | 0 | 0 |
| sonnet-starchy-6 | 24 | 0 | kept | $0.20 | 1.9 | 11 | 0k | 7k | 258k | 26k | 8 | 0 | 0 |
