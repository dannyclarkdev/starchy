| Model | Arm | Runs | Bugs fixed (mean) | Regressions (mean) | Design kept | Cost (mean) | Minutes (mean) | Turns (mean) | Output tokens (mean) | All tokens (mean) | Runs that fixed each bug |
|---|---|---|---|---|---|---|---|---|---|---|---|
| sonnet | starchy | 6 | 28.2 / 30 | 0.0 | 6 / 6 | $0.20 | 2.2 | 10 | 7k | 263k | M1:6 M2:4 M3:6 M4:6 M5:6 M6:6 M7:6 M8:6 M9:6 M10:6 M11:6 M12:6 M13:6 M14:6 M15:6 M16:6 M17:6 M18:6 M19:6 M20:6 M21:6 M22:6 M23:5 M24:0 M25:6 M26:4 M27:6 M28:6 M29:6 M30:6 |
| opus | starchy | 6 | 28.0 / 30 | 0.0 | 6 / 6 | $1.14 | 6.1 | 22 | 24k | 571k | M1:6 M2:6 M3:6 M4:6 M5:6 M6:6 M7:6 M8:5 M9:6 M10:6 M11:6 M12:6 M13:6 M14:0 M15:6 M16:6 M17:6 M18:6 M19:6 M20:6 M21:6 M22:6 M23:6 M24:6 M25:6 M26:5 M27:2 M28:6 M29:6 M30:6 |

| Run | Fixed | Regressions | Design | Cost | Min | Turns | Input | Output | Cache read | Cache write | starchy calls | Outside reads | Exit |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| opus-starchy-1 | 28 | 0 | kept | $1.22 | 6.5 | 23 | 0k | 27k | 508k | 73k | 17 | 0 | 0 |
| opus-starchy-2 | 28 | 0 | kept | $1.23 | 6 | 20 | 0k | 26k | 541k | 76k | 7 | 0 | 0 |
| opus-starchy-3 | 28 | 0 | kept | $1.21 | 6.5 | 21 | 0k | 25k | 614k | 73k | 7 | 0 | 0 |
| opus-starchy-4 | 29 | 0 | kept | $1.03 | 5.5 | 22 | 0k | 22k | 463k | 64k | 10 | 0 | 0 |
| opus-starchy-5 | 27 | 0 | kept | $1.07 | 6.2 | 19 | 0k | 23k | 395k | 66k | 7 | 0 | 0 |
| opus-starchy-6 | 28 | 0 | kept | $1.07 | 5.7 | 27 | 0k | 24k | 343k | 66k | 8 | 0 | 0 |
| sonnet-starchy-1 | 29 | 0 | kept | $0.18 | 2.1 | 9 | 0k | 6k | 195k | 23k | 7 | 0 | 0 |
| sonnet-starchy-2 | 29 | 0 | kept | $0.18 | 1.9 | 9 | 0k | 6k | 197k | 26k | 6 | 0 | 0 |
| sonnet-starchy-3 | 28 | 0 | kept | $0.22 | 2.2 | 10 | 0k | 8k | 241k | 29k | 8 | 0 | 0 |
| sonnet-starchy-4 | 29 | 0 | kept | $0.21 | 2.2 | 11 | 0k | 7k | 267k | 28k | 8 | 0 | 0 |
| sonnet-starchy-5 | 27 | 0 | kept | $0.19 | 2.3 | 10 | 0k | 6k | 234k | 26k | 7 | 0 | 0 |
| sonnet-starchy-6 | 27 | 0 | kept | $0.21 | 2.3 | 10 | 0k | 8k | 246k | 28k | 9 | 0 | 0 |
