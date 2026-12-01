# DynAmic Report: Evaluation Results (draft)

Nov 19, 2026 · Core, Data and Evaluation workstream

> Draft for the report. Numbers in **[brackets]** have to come from the final run of `scripts/run_eval.py` against the frozen code. Numbers without brackets are from the Nov 14 run on the mock corridor and must be re-checked before submission.

## What we measured

DynAmic is judged on three metrics, plus two supporting checks. All of them come from deterministic code. No LLM takes part in computing any metric, so every result can be reproduced by rerunning the harness.

| Metric | Question it answers | How it is computed |
| --- | --- | --- |
| Reserve integrity | Does a plan ever let the battery fall below the reserve? | About 100 simulated trips across both cars, all battery variants, a range of starting charge, departure times and traffic levels. Each leg's predicted arrival charge is checked against that leg's reserve. |
| Score agreement | Does the Night Confidence Score match what people judge? | Computed score band compared with the agreed rating from two independent raters, on the half of audited stops not used for tuning. |
| Failure recovery | When a tool fails, does the agent still reach a valid answer? | Runs with injected failures (charger offline, missing place data, routing timeout). The harness re-checks the final plan and does not take the agent's own verdict. |
| Determinism (supporting) | Do the same inputs always give the same outputs? | Each scenario is run twice and the outputs are compared. |
| Unknown signals (supporting) | How much of each score rests on missing data? | Share of score inputs reported as unknown, per stop. |

## Results

### Reserve integrity

| | Result |
| --- | --- |
| Trips simulated | 100 **[confirm]** |
| Trips planned | 88 **[confirm]** |
| Trips refused (no reachable charger) | 12 **[confirm]** |
| Legs below reserve | 0 **[confirm]** |

No planned trip let the predicted charge fall below the reserve. The 12 refused trips are intended behaviour: when no charger is reachable without breaching the reserve, the planner refuses rather than returning a plan that cuts into it. **[Add: which starting conditions caused the refusals, e.g. low starting charge on the smaller battery.]**

These figures are from the mock corridor. **[If the audit import ran: replace with the run on the real corridor dataset, and say so.]**

### Score agreement

**[Pending the desk audit.]** The worksheet lists 29 candidate stops on NH 75. Each needs a night rating from two raters working separately with the 1 to 5 rubric. Where they differ by 1, the lower rating is taken. Where they differ by 2 or more, the stop is discussed and settled.

Report here:
- Stops audited and rated: **[n]**
- Agreement between the two raters before discussion: **[n of n within 1 point]**
- Tuning half / test half: **[n / n]**
- Agreement between the computed band and the agreed rating on the test half: **[n of n, or %]**

If the audit is not finished by submission, say so plainly and report the measurement setup without a number. Do not report agreement measured on mock rows.

### Failure recovery

**[Pending the agent's run logs.]** Until they arrive, the harness scores a scripted, no-LLM baseline.

| Injected failure | Runs | Recovered | Asked a justified question | Gave up |
| --- | --- | --- | --- | --- |
| Charger offline at arrival | **[n]** | **[n]** | **[n]** | **[n]** |
| Place data missing | **[n]** | **[n]** | **[n]** | **[n]** |
| Routing timeout | **[n]** | **[n]** | **[n]** | **[n]** |

A run counts as recovered only if the final plan's numbers re-check, every leg stays above reserve, and no stop is offline at arrival. A question counts only when no valid plan existed. **[State which agent produced the runs, and whether the numbers are for the LLM agent or the scripted baseline.]**

### Supporting checks

- Determinism: **[n of n scenarios gave identical output on the second run]**.
- Unknown signals: **[median and worst share of unknown inputs per stop]**. Stops with many unknowns get wider, more cautious scores, and the plan lists those unknowns.

## Findings

1. **The Shiradi Ghat is the binding constraint.** In the desk audit we found no car fast charger between Sakleshpur (about km 225) and Nelyadi (about km 285). The last charger before the ghat that we could confirm is a single 24 kW unit at Sakleshpur, and reviewers report long queues there. The planner therefore makes cars arrive at Sakleshpur with more charge, or charge longer there, so that it covers the ghat with the reserve intact. **[Confirm with one example plan.]**
2. **Public listings disagree.** For Hotel Sky Birds, Statiq lists 50 kW and 24 kW DC while Open Charge Map lists up to 200 kW. We used the lower figure throughout, which makes charging times conservative.
3. **Refusing is part of being correct.** A planner that never refuses would have to breach the reserve on some trips. The refusal rate shows where the corridor has too few chargers for a given car and starting charge.

## Limitations

- Charger status is simulated, not live. Reliability scores use scripted status and published reviews.
- Route distances are approximate, and the routing source with traffic data is not yet confirmed. Without traffic, the reserve falls back to the time-of-day rule (25% on weekends and from 5 pm to 9 pm, otherwise 15%).
- Highway efficiency is a stated assumption (62% of claimed MIDC range), not a measurement. Hills, air conditioning and speed on the ghat may need more.
- The Night Confidence Score describes conditions at a stop (shops open, distance to a hospital and a police station, how isolated it is). It is not a safety rating.
- Night ratings are subjective. The written rubric and two independent raters reduce this but do not remove it.
