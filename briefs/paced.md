# Paced run of the standard mission

Read `AGENT_BRIEF.md` in the repository root first, and follow it exactly: same mission, same tools, same rules, same report files (`results/<PERSONA>/report.md` and `results/<PERSONA>/findings.json`).

Three rules on top of it:

1. **Pace every model call.** Before every screenshot you take, first run `sleep 5`. The model API on this key allows 15 requests a minute; a burst of calls ends the run with a quota error and no report.
2. **Keep the session short.** At most 25 actions in total. Explore the app's main flow as your persona, then stop.
3. **Never end without a report.** If you reach the action limit, or a command returns a quota, rate-limit or 429 error, stop acting and write `report.md` and `findings.json` immediately with what you have seen so far. A short honest report is worth more than an exploration that ends with nothing.
