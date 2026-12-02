# Frota Certa

**How many buses Rio really needs: every bus's day rebuilt from the City's trip records, regularity and bunching measured per line, and the minimum fleet that runs the same trips proved by optimisation.**

Every week the City records about 250,000 completed bus trips, on more than 400 lines, run by about 3,800 vehicles. Each record has the line, direction, vehicle, departure and arrival. Frota Certa uses those records to answer, with proofs, three questions:
- How regular is each line?
- How many buses were really needed to run what was run?
- How should the air-conditioned and accessible buses be spread fairly across the lines?

## The hard problem

1. **Rebuilding each bus's day.** Trips are chained by vehicle and checked for overlaps, gaps and impossible turnarounds. Terminals and turnaround times are inferred from the trips themselves, because the table has no route shapes.
2. **Regularity.** Headways per line, direction and hour; bunching (two buses together, then a long gap); excess waiting time against the scheduled interval; a regularity report per consortium.
3. **Minimum fleet.** Vehicle scheduling: cover every observed trip with as few buses as possible, respecting turnaround times and dead-running between terminals.
   - **Single terminal or line:** solved exactly as a minimum-cost flow, with a lower bound from the maximum number of simultaneous trips.
   - **Whole consortium:** a large flow model with dead-running between terminals, checked against an exact MILP on small days.
4. **Fair allocation of features.** Assign the buses with air-conditioning and lifts to lines and times so that exposure is fair across bairros, with the fleet fixed. This is an assignment problem with fairness constraints, solved exactly.
5. **What-if.** Change the frequency of a line and see the fleet, the regularity and the cost in vehicle-hours.

## How it is checked

- Every chaining and headway rule has tests on generated days with known answers.
- The flow model is compared with an exact MILP on small days and with brute force on tiny ones.
- The lower bound gives a proved gap on every real day.
- The allocation is checked by an independent fairness checker.

Exact targets are in [ROADMAP.md](ROADMAP.md).

## Data

Open data of the City of Rio de Janeiro (Data.Rio), from the public BigQuery project `datario`:
- `transporte_rodoviario_municipal.viagem_onibus` (completed trips);
- `licenciamento_veiculo` (fleet features);
- `dados_mestres` (streets and bairros).

The tables are exported and uploaded in a session. Until then, tests run on generated days in the same columns. Vehicle ids are fleet numbers, not people, and no plate is used.

## Rules this project follows

- No machine learning: graph algorithms, linear and integer programming.
- Every fleet number comes with a proved lower bound.
- Results describe trips that were run, not passenger demand (which is not in the data).

## Status

Starting point only. See [ROADMAP.md](ROADMAP.md) and [docs/research.md](docs/research.md).

## Built with

Python 3.12, NumPy, HiGHS (`highspy`), FastAPI and a TypeScript page.

## Setup

```bash
python3 -m venv .venv
. .venv/bin/activate
pip install -e ".[dev]"
pytest
```

## License

MIT. See [LICENSE](LICENSE).
