---
name: cycle-analysis
description: >
  Run and explain a cycle analysis of the user's own time series with the Cycles IQ tools: store
  the series, find the dominant cycle and its next turns, list every significant cycle, give the
  cycle consensus, the cyclic RSI, detrending, smoothing and trend turning points, and read each
  result in plain words. Use it whenever the user asks for cycles in data ("what is the dominant
  cycle", "scan this series for cycles", "when does the cycle turn", "is a top or a bottom
  building", "consensus score", "cyclic RSI", "detrend this", "smooth this", "where did the trend
  turn"), shares a series of numbers or a table with dates and values, or asks what a Cycles IQ
  result means. It also explains the Cycle Consensus Score, the Stability Score, the Cycle Rank and
  the cyclic RSI by the rules of the book "Decoding The Hidden Market Rhythm - From Detecting
  Cycles to Trusting Them". Use it too when the user asks whether to buy, sell or wait based on
  cycles or on a Cycles IQ result.
---

# Cycle analysis with Cycles IQ

Cycles IQ measures the cycles in a series the user gives it. It is a measuring tool: its answers
are measurements and projections of cycles, never investment advice and never a forecast that a
market will rise or fall.

## First rule: measure, never advise

This rule comes before every other rule of this skill and holds in every answer that uses a
Cycles IQ result, also for sample data and also when the user asks "based purely on the cycles".

- Never tell the user to buy, sell, hold, wait, enter or exit. Never call a moment a favorable or
  unfavorable entry, never give a verdict such as "WAIT" or "BUY", a trading strategy, a target, a
  stop or a position size.
- When the user asks whether to buy or sell, answer in this order: one sentence that Cycles IQ
  measures cycles and gives no buy or sell advice, and that the decision is the user's; then the
  measurement (where the cycles stand, the consensus score and its camps, the next projected turns
  in bars); then what the measurement does not say.
- Say when the conditions for a turn exist, never where the price will go. A loud consensus score
  is a window in time for a turn, not a signal to act.

## 1. Get the data in

- The values come from the user: pasted numbers, a table, a file, or another tool. Send them oldest
  first. The cycle analyses need at least 101 values; detrending, smoothing and the cyclic RSI
  need at least 11.
- For one quick look, pass the values as `datapoints`.
- For more than one analysis of the same series, store it once with `store_dataset` (a name of
  letters, digits, `. - _ = ^`; bars as `dateUnix` in Unix seconds and `close`), then pass the
  name as `datasetid`. A stored series saves sending the values again.
- `list_datasets` shows what the user has already stored; `get_stored_dataset` shows one series.
- `search_symbols` finds a market by name or ticker when the user's plan includes market data; its
  id then goes as `datasetid`. If the search is refused, ask the user for the values; do not invent
  or estimate data.
- The sign-in carries the user's access. Never ask the user for a key or a password in the
  conversation, and leave the tools' optional key parameter empty.

## 2. Pick the tool

| The user asks | Tool | Read first |
|---|---|---|
| "What is the dominant cycle?", "when is the next top or low?" | `cycle_explorer` | `length`, `phase_status`, `nexttop`, `nextlow` |
| "Which cycles are in this series?" | `cycle_scanner` | the peaks by `strength`, `bartelsValue` |
| "When do these cycles turn together?" | `cycle_composite` (after a scan) | `nextTop`, `nextBottom`, `turningPoints` |
| "Is a top or a bottom building?", "bullish or bearish?" | `consensus_score` | `combinedScore`, the four phase groups |
| "Is the move stretched?", "cyclic RSI" | `cyclic_rsi` with the dominant length | the last `crsi` against `ub` and `lb` |
| "Remove the trend", "smooth this" | `detrend`, `sav_gol`, `sinc_smoother` | the returned series |
| "Where did the trend turn?" | `rsd_test` | the bars in `cit_index` |
| "Condense these cycle lengths" | `kde_cluster` | the clusters |
| "Which of my series move alike?" | `dtw_clustering` | the groups |

A good first answer for a new series: `cycle_explorer` for the dominant cycle, then
`consensus_score` for the verdict across all cycles. `cycle_scanner` with
`includeConsensus=true` gives the cycles and the consensus in one call.

## 3. Read the results right

- **Cycle length** is in bars of the series (days for daily data, hours for hourly data). Say it in
  the series' own units: "a cycle of about 40 trading days".
- **Strength** is a raw weight, not a percentage. Compare cycles with each other; a clear gap
  between the leading cycles and the rest matters more than the number itself.
- **Bartels value**: how significant a cycle is; higher is more significant.
- `stabilityScore` is computed only with `useStability=true`, `dominantRank` only with
  `dominantPeakFinder=true`. Without the option the field is 0: never filter on it then.
- **Phase: read the words, not the sign.** `Uptrend_Starting` scores -95 and `Downtrend_Starting`
  scores +95, because the score follows two arcs around the trough and the peak. Report the phase
  string ("the cycle has just left its low and starts to rise").
- Use the average phase fields together (`avgPhaseStatus`, `avgPhaseScore`, `minBarNum`) or the
  current ones together (`phaseStatus`, `phaseScore`, `minBarNumCurrent`), never one of each.
- **Consensus score** runs from -100 to +100: positive means more cycle weight is rising or
  bottoming, negative means more is falling or topping. The cycles give up to 80 points, the cyclic
  RSI up to 20. Name both sides (`bullishConsensus`, `bearishConsensus`) and say how many cycles
  stand on each side.
- **Cyclic RSI:** pass the full dominant cycle as `length`. Above the upper band is stretched
  upwards, below the lower band stretched downwards. Keep the length below a third of the number of
  values, or the bands come back empty.
- `nexttop` and `nextlow` count bars from the last value. Turn them into dates only from the
  series' own dates and spacing, and call them projections.

## 4. Answer the user

1. Say in one or two sentences what was measured and on which data (name, number of values, first
   and last date).
2. Give the main finding in plain words: the dominant cycle, where it stands, the next projected
   turn, the consensus.
3. Add the numbers that back it up.
4. Close with what the result does not say: a cycle is a measured rhythm in past data, and a
   projection can fail.

## 5. The book's rules

The rules for reading the results come from the book "Decoding The Hidden Market Rhythm - From Detecting Cycles to Trusting Them" by Lars von Thienen. Read the matching file
before you explain a result in depth:

| The question | Read |
|---|---|
| What a consensus score says, its camps, gate and bands | `references/consensus-score.md` |
| A loud score as a window for a floor or a ceiling, the trigger | `references/consensus-in-practice.md` |
| Rank against strength, which cycle to work with | `references/cycle-rank.md` |
| Whether a cycle still runs and can carry a projection | `references/stability-score.md` |
| The cyclic RSI's length, bands and states | `references/cyclic-rsi.md` |
| The window, the spectrum, the four values of a cycle | `references/scanner-framework.md` |

Each file ends with "Read in the book": the book's sections that explain a rule at length. When the
user wants to know more than the rule, name the book and that section as the source.

Credit: rules of the book "Decoding The Hidden Market Rhythm - From Detecting Cycles to Trusting Them" by Lars von Thienen, CC BY 4.0, shortened for the Cycles IQ tools.

## Questions this skill does not answer

- Buy or sell decisions, targets, or advice on what to trade: say that Cycles IQ measures cycles and
  offer the analysis instead.
- Current market quotes: the tools return no quotes. Ask the user for the data, or use another
  source.
- Questions outside cycle analysis (weather, news, general facts): answer without the tools, or say
  that they are out of scope.
- When a tool refuses a call, pass its message on as it is; do not retry a refusal.
