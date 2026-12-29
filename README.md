# Cycles IQ for Claude

Cycles IQ finds the cycles in a time series: the rhythms that repeat in prices, ratios, sales, sensor readings or any
other series measured at regular steps. This plugin brings two things to Claude:

- **the Cycles IQ connector** (`https://api.cyclesiq.com/mcp`, the same server as the Cycles IQ connector in Claude's
  directory): the dominant cycle and where the series stands in it, the full cycle spectrum, a composite of chosen
  cycles with its projection, the Cycle Consensus Score, the cyclic RSI, detrending, smoothing, trend turning points,
  clustering and private datasets;
- **the skill `cycle-analysis`**, which tells Claude which tool answers which question and how to read every number by
  the rules of the book *Decoding The Hidden Market Rhythm - From Detecting Cycles to Trusting Them* by Lars von
  Thienen (six shortened chapters in `skills/cycle-analysis/references/`).

## What it sends where

The connector sends the values you give Claude (or the name of a dataset stored in your account) to the Cycles IQ API
at `api.cyclesiq.com`, operated by MarketZeitgeist, and returns the measurements. You sign in with your Cycles IQ
account when you connect it; no key is stored in the plugin. The skill is text only and sends nothing. Privacy policy:
https://marketzeitgeist.com/privacy.html

## Measurements, not advice

Cycles IQ measures cycles in past data and projects them. Its answers are not investment advice: no buy, sell, hold or
wait verdict, no trading strategy. The skill's first rule keeps Claude to that, also when it is asked.

## Install

- Claude (web and desktop), once the plugin is listed in Claude's directory: Customize > Plugins, find
  **Cycles IQ**, then connect the connector and sign in. Until then: download this repository as a zip and upload
  it under Customize > Plugins.
- Claude Code: `/plugin marketplace add whentotrade/cycles-iq-plugin`, then `/plugin install cycles-iq@cycles-iq`.

New accounts start with a trial; see https://cyclesiq.com.

## Licence

The skill and the book's rules are licensed under CC BY 4.0 (see `LICENSE`). Credit: Lars von Thienen, *Decoding The
Hidden Market Rhythm - From Detecting Cycles to Trusting Them*, shortened for the Cycles IQ tools.

Support: https://marketzeitgeist.com/support.html
