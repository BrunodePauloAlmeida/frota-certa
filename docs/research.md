# Research notes

Facts measured on 2 December 2026 by querying the public BigQuery project `datario` (Data.Rio, City of Rio de Janeiro).

## Trips (`datario.transporte_rodoviario_municipal.viagem_onibus`)

- Columns: date, trip id, departure and arrival time, mode, consortium, system, day type, line (`servico`), route, trip and shape ids, direction, vehicle id, planned distance, trip time.
- Week of 2–8 November 2026: 249,527 trips, 433 lines, 3,831 vehicles, 940 shape ids.
- Seven consortia appear in 2026 (data up to 26 November): Internorte, Intersul, MOBI-Rio, Santa Cruz, Transcarioca, GTU and TUSE.
- The table refers to shape ids but the shapes themselves are not in `datario`.

## Fleet (`datario.transporte_rodoviario_municipal.licenciamento_veiculo`)

- On 2 December 2026 the licence table listed 5,438 buses: 4,722 with air-conditioning, 5,421 with a lift, mean age 5.3 years (from the year of manufacture).

## Not available

- The GPS tables (`gps_onibus`, `gps_brt`) are views on another project and are not readable with public access, so the project does not depend on them.

## Methods (standard references)

- Single-depot vehicle scheduling is solvable in polynomial time as a minimum-cost flow or matching problem. The minimum number of vehicles for a fixed set of trips is a minimum chain cover of the "can follow" order (Dilworth), bounded below by the maximum number of trips that overlap in time.
