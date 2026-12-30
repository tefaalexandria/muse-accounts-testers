# Short, slow-paced run of the standard mission

Read `AGENT_BRIEF.md` in the repository root first and follow it exactly: same mission, same tools, same rules, same report files (`results/<PERSONA>/report.md` and `results/<PERSONA>/findings.json`).

Five limits on top of it, in this order:

1. **Before every single action, run `sleep 10` first.** An action is one screenshot, one tap, one swipe or one type. Do the sleep as its own command, before the action, every time, with no exception.
2. **At most 4 actions in total.**
3. **After the 4th action, stop.** Do not explore further.
4. **Write the report no matter what.** The moment you reach the action limit, or any command returns a quota, rate-limit, 429 or API error, stop immediately and write `report.md` and `findings.json` with what you have seen so far.
5. The report comes first: writing it is more important than any more exploration. A short honest report is worth more than a session that ends with nothing.
