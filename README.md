# Air Freight Capacity Allocation (Excel Solver)

Allocate weekly air-freight shipments to carriers at the lowest total cost, subject to carrier capacity and service requirements, and measure how much the capacity limits cost.

> **All data in this repository is simulated.** Rates, surcharges, capacities, OTP and shipment details are assumptions I created for practice. They are not real carrier data, so absolute USD figures should not be read as real-world savings. The value of this project is the modelling approach.

## Problem

40 shipments go to 3 destinations (ICN, SIN, FRA). Each destination has 4 carriers (A-D) with a weekly capacity, an all-in rate (base + fuel + security surcharge, USD/kg), transit time and on-time performance (OTP). Each shipment must be assigned to exactly one carrier so that:

1. Total cost is minimised, where cost = chargeable kg x all-in rate;
2. No carrier exceeds its capacity;
3. The carrier's transit time is within the shipment's maximum transit days;
4. VIP shipments only go to carriers with OTP at or above a minimum threshold.

Chargeable weight = MAX(gross kg, L x W x H x pieces / 6000).

## Method

- Binary integer linear program: X[i,j] = 1 if shipment i is assigned to carrier j, solved with Excel Solver (Simplex LP, Integer Optimality = 0%).
- One model sheet per destination, since carriers and capacities are destination-specific.
- Benchmark: the "theoretical" cost assigns every shipment to its cheapest eligible carrier ignoring capacity. The gap between the planned and theoretical cost is the cost of the capacity limits.
- Summary sheet classifies each lane as FULL (utilisation >= 95%), SPARE (< 75%) or normal, ranks carriers by price within each destination, and flags where extra capacity is most worth negotiating.

## Files

| File | Content |
|---|---|
| `P1_final.xlsx` | Main workbook: baseline results, scenario comparison, conclusions |
| `P1_kich_ban_1.xlsx` | Solved workbook for scenario 1 (carrier B capacity +20%) |
| `P1_kich_ban_2.xlsx` | Solved workbook for scenario 2 (VIP OTP threshold 85%) |

Sheets inside each workbook:

| Sheet | Content |
|---|---|
| `Shipments` | 40 shipments with dimensions, weight, max transit days, VIP flag |
| `Lanes` | 12 carrier lanes: capacity, rates, transit days, OTP, VIP OTP threshold (`M1`) |
| `Model_ICN` / `Model_SIN` / `Model_FRA` | Decision variables (yellow), eligibility, cost, utilisation, Solver set-up |
| `Summary` | Cost vs theoretical, lane status, scenario comparison, conclusions |

## Results

| | Baseline | Scenario 1: carrier B capacity +20% | Scenario 2: VIP OTP threshold 90% -> 85% |
|---|---|---|---|
| ICN gap (USD) | 663.64 | 505.59 | 663.64 |
| SIN gap (USD) | 88.35 | 0.00 | 88.35 |
| FRA gap (USD) | 1,034.06 | 797.13 | 1,034.06 |
| **Total gap (USD)** | **1,786.05** | **1,302.72** | **1,786.05** |
| Total planned cost (USD) | 40,578.15 | 40,094.82 | 40,578.15 |

Key findings:

- Baseline cost is 4.6% above the theoretical minimum. FRA accounts for 57.9% of the gap because carriers A, B and C are all 99-100% full.
- Adding 20% capacity to carrier B (the cheapest at every destination) cuts the gap by 483.33 USD (27.1%). SIN's gap disappears, but B stays full at ICN and FRA, so +20% is not enough there.
- Lowering the VIP OTP threshold changes nothing: only 1 of 40 shipments is VIP, it needs 1-day transit, and only carrier D offers that.

## Limitations

- Simulated data and a single static week; no demand uncertainty.
- Shipments are indivisible and cost depends only on weight x rate (no minimum charges, no booking or handling cost).
- Scenario 2 has little effect because the data contains a single VIP shipment, so its result should not be generalised.

## How to run

Open `P1_final.xlsx`, go to a `Model_*` sheet, then Data > Solver and click Solve. Settings are already saved in each sheet.
