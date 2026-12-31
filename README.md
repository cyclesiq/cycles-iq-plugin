# Cycles IQ for Claude

Cycles IQ finds the cycles in a time series: the rhythms that repeat in prices, ratios, sales, sensor readings or any
other series measured at regular steps. This plugin brings two things to Claude:

- **the Cycles IQ connector**, the same server as the Cycles IQ connector in Claude's directory: the dominant cycle
  and where the series stands in it, the full cycle spectrum, a composite of chosen cycles with its projection, the
  Cycle Consensus Score, the cyclic RSI, detrending, smoothing, trend turning points, clustering and private datasets;
- **the skill `cycle-analysis`**, which tells Claude which tool answers which question and how to read every number by
  the rules of the book *Decoding The Hidden Market Rhythm - From Detecting Cycles to Trusting Them* by Lars von
  Thienen (six shortened chapters in `skills/cycle-analysis/references/`).

## What it sends where

The connector sends the values you give Claude (or the name of a dataset stored in your account) to the Cycles IQ API,
operated by MarketZeitgeist, and returns the measurements. You sign in with your Cycles IQ account when you connect
it; no key is stored in the plugin. The skill is text only and sends nothing. The privacy policy is linked on the
plugin's page in Claude's directory.

## Measurements, not advice

Cycles IQ measures cycles in past data and projects them. Its answers are not investment advice: no buy, sell, hold or
wait verdict, no trading strategy. The skill's first rule keeps Claude to that, also when it is asked.

## Getting started

Add the plugin from Claude's directory, connect the Cycles IQ connector and sign in with your Cycles IQ account. New
accounts start with a trial.

## Licence

The skill and the book's rules are licensed under CC BY 4.0 (see `LICENSE`). Credit: Lars von Thienen, *Decoding The
Hidden Market Rhythm - From Detecting Cycles to Trusting Them*, shortened for the Cycles IQ tools.

Support and documentation are linked on the plugin's page in Claude's directory.
