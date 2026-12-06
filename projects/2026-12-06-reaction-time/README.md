# Why Do More Choices Slow Us Down?

![Project visualization](visualization.svg)

**Field:** Cognitive Science  
**Date:** 2026-12-06  
**Type:** Reproducible computational demonstration

## The big question

> How does the number of alternatives affect reaction time?

## Why this is interesting

The Hick-Hyman relationship links choice count and response latency.

The experiment explores how a mathematical or algorithmic assumption
shapes the results. It is intended to inspire deeper investigation,
not to claim a new scientific discovery.

## What I built

- A working Python model or algorithm
- A deterministic computational experiment
- A CSV dataset containing 32 evaluated observations
- A custom SVG visualization
- A reproducibility check and automated tests

## Method

- Evaluated the stated mathematical model.

The experiment uses random seed `134863847381996`.

All observations are synthetic or algorithmically generated.
No human participant data were collected.

## Results

| Metric | Value |
|---|---:|
| Observations | 32 |
| First output | 220.00000 |
| Last output | 1030.60995 |
| Mean output | 816.11883 |
| Output range | 810.60995 |
| Endpoint slope | 26.14871 |

Across the evaluated range, the output **increased**.

This is a property of this particular model and parameter setting,
not evidence that all real-world systems behave the same way.

## Reproduce it

```bash
python3 reproduce.py
python3 -m unittest discover -s tests -v
```

## What this does NOT prove

- It does not establish causality.
- It does not validate the model against real-world data.
- It does not demonstrate a new scientific discovery.
- Its conclusions are limited to the implemented assumptions.

## Where to go next

1. Change a model assumption and compare the resulting curve.
2. Add uncertainty estimates or sensitivity analysis.
3. Find an appropriate openly licensed empirical dataset.
4. Compare this method with a competing algorithm.
5. Explain what would falsify the model's predictions.

## Project files

- `model.py` — self-contained computational experiment
- `data.csv` — generated observations
- `visualization.svg` — custom data visualization
- `reproduce.py` — checks reproducibility
- `tests/` — automated consistency checks

*Generated computationally by The Curiosity Lab.
Human review and independent empirical validation are encouraged.*
