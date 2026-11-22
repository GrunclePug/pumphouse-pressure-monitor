# Alerts

Phone alerts from Home Assistant.

## Starting list (to decide)

From the initial plan. None of these is settled: the triggers, thresholds and wording get decided one at a time, then tuned after watching the graphs for a week.

| Alert | Trigger | Likely meaning |
|-------|---------|----------------|
| Well pressure low | Well below 25 psi for 2 min | Well pump not keeping up, lost prime, or a leak (the switch cuts in at 30) |
| Booster starving | Booster inlet below 10 psi for 30 s | Filters badly clogged or the well can't supply; the SCALA2 will soon stop on dry-run |
| Filters need service | Filter pressure drop above (clean baseline + 8 psi) for 5 min | Media filter needs a backwash, or the self-cleaning filter is loading up |
| House pressure low | House below (SCALA2 setting − 10 psi) for 2 min | Booster fault or a big leak downstream |
| House pressure high | House above 80 psi | Something is wrong; normal is steady at the setting |
| Freeze warning | Pump house below 38 °F | Add heat before the pipes or the UV unit freeze |
| Sensor fault | Any sensor fault flag on | Broken wire or failed sensor |

The filter pressure drop only means something while water is flowing; at rest it reads near zero. The plan's clean baseline is the drop with fresh media at a steady flow (a shower running).

## Open questions

- **Delivery:** how alerts reach phones, and to whom.
- **Thresholds:** fixed in the automations, or settings that can be changed in Home Assistant.
- **Filter drop:** how to measure it only while water flows.
