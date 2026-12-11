# Team and schedule

One studio lead (you) owns all eight jobs. A volunteer gives feedback during testing. Schedule is four weeks relative to kickoff, with 43 hours of studio time estimated. The STUDIO 01 decision to start with Volt is complete. The clip task uses the completed STUDIO 02 concept and budgets two hours to prepare its release cut.

| Job | Owner | Hours |
|---|---|---:|
| Design | Studio lead | 5 |
| Code | Studio lead | 18 |
| Art | Studio lead | 6 |
| Sound | Studio lead | 3 |
| Testing | Studio lead, with volunteer feedback | 5 |
| Ads | Studio lead | 2 |
| Player support | Studio lead | 2 |
| Project management | Studio lead | 2 |
| **Total** | | **43** |

| Stage | Task | Owner / job | Hours | Must happen first | Result |
|---|---|---|---:|---|---|
| Week 1 · Try the idea | T1 Compare auto-fire and mouse aim | Lead / design | 2 | Volt-first scope | Choose one input setup |
| Week 1 · Try the idea | T2 Sketch three waves and the boss sweep | Lead / design | 2 | Volt-first scope | Wave and warning sketch |
| Week 1 · Try the idea | T3 Sketch opening and transition into wave 1 | Lead / design | 1 | T1 | Start-flow sketch |
| Week 2 · Make it | T4 Build movement, shots, and dash | Lead / code | 8 | T1, T3 | One controllable hero |
| Week 2 · Make it | T5 Add waves, final boss, win/loss, and retry | Lead / code | 10 | T2, T4 | A full run works end to end |
| Week 2 · Make it | T6 Draw Volt, zombies, arena, and warning | Lead / art | 6 | T2, T3 | Readable in-game sprites and cue |
| Week 2 · Make it | T7 Add shot, dash, and boss-warning sounds | Lead / sound | 3 | T2, T4 | Three distinct sound cues |
| Week 3 · Test it | T8 Ask a new player how to win after one attempt | Lead / testing | 1 | T5–T7 | Record their answer and confusion |
| Week 3 · Test it | T9 Complete a Volt run and verify retry after losing | Lead / testing | 2 | T5–T7 | Win and loss checks pass |
| Week 3 · Test it | T10 Check the sweep during a crowded fight | Lead / testing | 2 | T5–T7 | Warning is visible and audible under pressure |
| Week 4 · Release it | T11 Prepare the STUDIO 02 clip and short ad cut | Lead / ads | 2 | STUDIO 02 clip, T10 | Labeled promo cut and store copy |
| Week 4 · Release it | T12 Write controls and support instructions | Lead / player support | 2 | T8, T9 | Short guide and bug-report route |
| Week 4 · Release it | T13 Package the Windows build | Lead / project management | 2 | T9–T12 | Tested package and release assets ready for review |

**Stage results.** Week 1 ends with the input and wave plan. Week 2 ends with a playable full run. Week 3 ends with recorded results for a first-time player, win/loss, and warning visibility. Week 4 ends with a tested build and review-ready materials.

| Delay | Backup plan |
|---|---|
| Boss logic takes longer | Keep a single telegraphed sweep and recovery window. Reuse zombie art for the boss. |
| Production art slows down | Reuse STUDIO 02 art and one city block. Keep Quarantine Plaza and Echo for later. |
| Tester cancels | Ask a second volunteer and keep a recorded full run for technical review. Move the first-time-player test to the next available session. |