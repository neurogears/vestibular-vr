# Cohort12 experiment session card (Leonidas)

Version 10 Dec 2026. V = vehicle (saline), D = drug.

## Counterbalancing (random, seed 20261210)

| Mouse | Day | Order | Week 50 | Week 51 | Week 2 | Week 3 |
|---|---|---|---|---|---|---|
| 990 | Thu | V-D-V-D | 10 Dec: V | 17 Dec: D | 14 Jan: V | 21 Jan: D |
| 991 | Thu | D-V-D-V | 10 Dec: D | 17 Dec: V | 14 Jan: D | 21 Jan: V |
| 1002 | Thu | D-V-D-V | 10 Dec: D | 17 Dec: V | 14 Jan: D | 21 Jan: V |
| 988 | Fri | V-D-V-D | 11 Dec: V | 18 Dec: D | 15 Jan: V | 22 Jan: D |
| 989 | Fri | D-V-D-V | 11 Dec: D | 18 Dec: V | 15 Jan: D | 22 Jan: V |
| 1003 | Fri | V-D-V-D | 11 Dec: V | 18 Dec: D | 15 Jan: V | 22 Jan: D |

## Files

- Workflow: `src\Workflows\MainExperiment\Main_Cohort12_experiment_v2_torque.bonsai`
- Settings: `src\cohort12_experiment_v2.yml` (shown on the main screen as `SessionSettingsPath`)
- Save folder: `LogPath` on the main screen (LoggingControl). Check it before every session.

Both files are in `C:\Users\ONIX\source\nora-dev\vestibular-vr`.

## Session

Blocks: 15 min, injection (as long as needed), 35 min. Mismatches in blocks 1 and 3; none in the injection block.

1. Start, wait 3 s, stop, start.
2. Shift+C (cameras), Shift+R (recording), Shift+S (sync), Shift+Space (home platform, block 1 starts).
3. Check the head-torque plots (`LoadCellHardware` group: Ch4 = right, Ch7 = left). At rest, with the mouse in, both should sit well away from ±31000.
4. After 15 min the injection block starts by itself: screens black, platform turns to the injection position. Inject.
5. Shift+I ends the injection block; block 3 starts (35 min).
6. At the end: Shift+D, then stop.

## Rules

- Do not turn the platform by hand between workflow runs: the motor jumps at the next start. Use the step keys or Shift+H.
- Head-torque offsets: only if Ch4 or Ch7 sits near ±31000 at rest. Shift+O / Shift+L change the right channel's (Ch4) offset by +1 / −1, Shift+P / Shift+; the left channel's (Ch7). Small steps; the board keeps the value.
- Keep the head-torque board's USB on its own hub (second USB line), not on the hub with H1.
