# BASELINE

A prototype for astronaut health self-assessment. It compares six simulated readings with a personal baseline, and it shows a health claim only after that claim has been checked against a NASA or Canadian Space Agency source.

**[Open the live demo](https://afraim10.github.io/baseline-spaceapps-2026/)** · [Technical notes](docs/TECHNICAL.md) · [Offline tests](https://afraim10.github.io/baseline-spaceapps-2026/tests.html)

> **Prototype, not medical advice.** All readings, baselines and thresholds are simulated. This is not a validated clinical tool. Do not enter real personal health data.

## Background

Solo entry to the NASA Space Apps Challenge 2026, started at the 48-hour 6th of October local event at Badr University in Cairo. The version submitted at the event was plain; it was redesigned afterwards.

## The rule behind it

Unsupported claims do not appear. Every statement shown carries its source and location, and I checked each one by hand. Sections without a verified source stay empty instead of being filled with a guess. My own interpretations are labeled as mine.

- 14 claims, all checked
- 10 NASA and Canadian Space Agency pages cited

## What it does

- Tracks heart rate, blood pressure, body temperature, blood glucose, sleep and mood against a fixed personal baseline
- Marks a reading as not comparable when its context differs, and never defaults to a healthy status when data is missing or older than 48 hours
- Links indicators to NASA's five hazards of human spaceflight through checked claims, and labels any link that is my interpretation
- States plainly that none of the six indicators measures radiation exposure

## Run it

Open `index.html` in a browser. There is no server, build step or installation, and it works offline. Open `tests.html` to run the status and entry-validation tests.

## Author and AI use

I set the scope, directed the design and did the scientific source review. The code, tests, drawings and logo were made with AI assistance; [the technical notes](docs/TECHNICAL.md#ai-use) list which tool did what. No NASA logos are used, and the project is not endorsed by NASA.

## Limitations

- The thresholds are illustrative, not clinical.
- Guidance is incomplete by design, because unsourced sections stay empty.
- Passing tests show that the logic works, not that the science is validated.
- No sensors or live telemetry are connected.
