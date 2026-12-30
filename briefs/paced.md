# Short, paced run of the standard mission

Read `AGENT_BRIEF.md` in the repository root first and follow it exactly: same mission, same tools, same rules, same report files (`results/<PERSONA>/report.md` and `results/<PERSONA>/findings.json`).

Four limits on top of it, in this order:

1. **At most 6 actions in total.** A screenshot counts as one action, a tap counts as one action.
2. **Before every action, run `sleep 5` first.**
3. **After the 6th action, stop.** Do not explore further.
4. **Write the report no matter what.** If you reach the action limit, or any command returns a quota, rate-limit, 429 or API error, stop immediately and write `report.md` and `findings.json` with what you have seen so far. The report is mandatory and comes before any further exploration. A short honest report is worth more than an exploration that ends with nothing.
