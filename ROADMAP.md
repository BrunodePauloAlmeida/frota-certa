# Roadmap

## Where this is going

A fleet audit for Rio's buses: for any day and consortium, how regular the service was, how many buses it needed at minimum (with proof), and how fairly the better buses were spread.

## Constraints

- The workspace desktop has no internet. The trip and fleet tables are exported from BigQuery and uploaded in a session; until then, everything runs on generated days in the same columns.
- No route shapes or stop locations in the data: terminals and dead-running times are inferred from the trips.
- No passenger counts: nothing here claims what passengers want.

## Phases

### 1. Trips and vehicle days
- [ ] Loader and cleaner for trips (duplicates, negative or impossible durations, overlaps on one vehicle)
- [ ] Generated days with known chains, headways and minimum fleet
- [ ] Vehicle-day chains; turnaround statistics per line and terminal

### 2. Terminals and dead-running
- [ ] Terminal inference from direction changes on the same vehicle
- [ ] Minimum observed turnaround per terminal; dead-running times between terminals from vehicles that switch lines

### 3. Regularity
- [ ] Headways per line, direction and hour; bunching index; excess waiting time
- [ ] Brute-force check of every metric on small generated days

### 4. Minimum fleet
- [ ] Lower bound: maximum number of trips running at once, plus turnaround
- [ ] Minimum-cost flow model per line and per consortium
- [ ] Exact MILP for small days; brute force for tiny ones
- [ ] Report: vehicles used against the minimum, with the proved gap

### 5. Fair allocation
- [ ] Fleet features by vehicle (air-conditioning, lift, age)
- [ ] Assignment model with fairness constraints by bairro served
- [ ] Independent checker for capacity and fairness

### 6. What-if and page
- [ ] Frequency changes and their effect on fleet and vehicle-hours
- [ ] Page: line timeline, vehicle chains, regularity map, fleet report

## Done means

- On 500 generated days, chains, headways and the minimum fleet equal the known answers exactly.
- The flow model equals the exact MILP on 300 small days and brute force on 1,000 tiny ones.
- For every consortium and every day of a full month of real trips, the minimum fleet is computed with a proved gap of 0% (flow optimality certificate). Each day solves in under 60 seconds.
- The regularity metrics on real data match a separate slow implementation on 50 sampled line-days.
- The fair allocation passes the independent checker on every day, and is solved to optimality.
- Same inputs, same outputs, byte for byte.

## Open decisions

- What counts as an impossible turnaround (below which minimum).
- How to treat lines whose vehicles never switch terminals.
- Which fairness measure: worst bairro, or a spread measure.
- Whether to model depots, which the data does not name.

## Later

- Driver duties (crew scheduling) on the same chains.
- Comparing BRT and ordinary buses.
