# Uzbekistan Aviation Research: Remaining Data Needs

Package date: 2026-08-11

## Purpose

This file explains which information is still required before the eight-stage aviation research roadmap can be completed. It should be used together with `02_consolidated_analysis_database.xlsx`.

The existing database is sufficient for descriptive national aviation trends, macro-demand context, operator and airport metadata, selected airport and route snapshots, rail travel-time comparisons, and Uzbekistan Airways business-plan targets.

It is not yet sufficient for HHI, fare elasticity, airline load factors, private-airline profitability, detailed cost decomposition, sector financing totals, or a final causal diagnosis of the market.

## Priority 1: Airline-route market panel

Required variables:

- Airline-route-month passengers
- Seats offered
- Scheduled flights
- Completed flights
- Cancelled flights
- Domestic/international classification
- Origin and destination airport

Requested period: 2019-2026, monthly.

Preferred sources: Civil Aviation Agency, Uzbekistan Airports, individual airlines, or a properly licensed OAG/Cirium dataset.

Why needed: market shares, HHI, route competition, service frequency, capacity and cancellation analysis cannot be produced without this panel.

## Priority 2: Capacity, utilization and reliability

Required variables:

- Available seat kilometres (ASK)
- Revenue passenger kilometres (RPK)
- Load factor
- Aircraft utilization
- Delays and delay minutes
- Cancellation reasons

Requested period: 2019-2026, monthly or annual depending on the variable.

Preferred sources: Civil Aviation Agency, airlines and Uzbekistan Airports. Paid operational databases may be used only with a valid licence.

Why needed: these variables are necessary to test whether aircraft are underutilized and whether fixed costs are being distributed across too few passengers.

## Priority 3: Systematic fares

Required variables for every observation:

- Collection timestamp
- Search date and departure date
- Booking horizon
- Origin and destination
- Airline
- One-way or return
- Fare family
- Base fare
- Taxes and fees
- Baggage allowance
- Refund/change conditions
- Total payable fare and currency

Collection design: a manually approved and logged weekly pilot across selected domestic and international routes. Airline terms, robots rules, login restrictions and personal-data limits must be respected. No CAPTCHA, payment or identity flow should be bypassed.

Why needed: the existing airfare pilot contains zero fare observations. Price-per-100-km benchmarking, price fairness and fare elasticity cannot be calculated yet.

## Priority 4: Airline financial statements and costs

Required variables by airline and year:

- Revenue
- Passenger revenue and cargo revenue
- Fuel expense
- Airport and navigation charges
- Aircraft lease expense
- Maintenance expense
- Staff expense
- Depreciation
- Other operating costs
- Operating profit and net profit
- Total assets, liabilities and equity
- Cash flow and capital expenditure

Requested period: 2019-2026, annual and quarterly where available.

Preferred sources: company disclosures, company requests, official registry/tax disclosures and audited statements.

Important distinction: Uzbekistan Airways reports have been acquired, but extracted figures still need manual table verification. Private-airline statements remain missing.

Why needed: cost decomposition, markup, profitability and international financial-ratio comparisons are not defensible without consistent actual statements.

## Priority 5: Financing, subsidies and guarantees

Required variables:

- Debt stock at year-end
- New loan disbursements during the year
- Repayments during the year
- Interest rate, currency and maturity
- Lender and borrower
- Financing purpose
- Government subsidy
- Government guarantee
- Equity investment and investor
- Approval, disbursement and outstanding-balance definitions

Requested period: 2019-2026.

Preferred sources: airlines, lenders, Central Bank data providers, Ministry of Economy and Finance, transport agencies and investment announcements.

Why needed: the current database contains eleven numeric financing observations, but their definitions do not support sector totals, rankings or loan-to-revenue ratios.

## Priority 6: Airport traffic and the new Tashkent airport

Required variables:

- Airport-month or airport-year passengers
- Domestic and international passengers
- Aircraft movements
- Cargo and mail
- Terminal and runway capacity
- Transit passengers
- New-airport opening date and phased capacity
- Forecast annual passengers, flights and cargo
- Capital cost and financing structure
- Catchment and transfer-traffic assumptions

Requested period: 2019-2026 actuals plus official forecast years.

Preferred sources: Uzbekistan Airports, Civil Aviation Agency, government project documents and official feasibility/forecast publications.

Why needed: the current database has airport metadata and four public traffic statements, not a complete airport panel or a validated new-airport forecast model.

## Priority 7: Demand by border mode and ground-transport fares

Required variables:

- Arrivals to Uzbekistan by air
- Departures from Uzbekistan by air
- Rail fares by route, class and collection date
- Bus fares by route and collection date
- Rail and bus passenger volumes by route where available

Requested period: air arrivals/departures for 2019-2026; ground fares from a controlled 2026 collection onward.

Preferred sources: Statistics Agency, Border Service, Uzbekistan Railways and licensed/public bus sources.

Why needed: total tourism arrivals and departures must not be treated as air-mode movements. The current rail data support schedule and travel-time comparison only.

## Priority 8: Harmonized international benchmarks

Required comparator variables for selected middle-income countries and airlines:

- Fare per 100 km using comparable booking horizons and fare conditions
- Passengers and passenger-km per capita
- ASK, RPK and load factor
- Aircraft utilization
- Fuel, airport and staff cost shares
- Operating margin and debt-to-revenue ratios
- Airport charges and aviation fuel prices

Selection rule: use comparable middle-income countries, similar route lengths and consistent currency/PPP treatment. Definitions and years must be harmonized before comparison.

Why needed: the project currently has benchmark references but no harmonized analysis-ready international panel.

## Recommended acquisition order

1. Submit the official airline-route, capacity and airport request to the Civil Aviation Agency and Uzbekistan Airports.
2. Manually verify the acquired Uzbekistan Airways financial-statement tables.
3. Request private-airline statements, cost data, debt, subsidies and guarantees.
4. Approve and run a small controlled airfare and rail-fare pilot.
5. Acquire official new-airport forecasts and assumptions.
6. Build and validate the international benchmark panel.
7. Only then calculate HHI, fare-per-100-km comparisons, load factors, financing ratios, profitability measures and final policy conclusions.

## Analysis restrictions until acquisition is complete

- Do not calculate HHI from route snapshots.
- Do not estimate fare elasticity without repeated timestamped fares and demand observations.
- Do not infer load factor from passengers alone.
- Do not treat business-plan targets as actual Uzbekistan Airways performance.
- Do not aggregate the eleven financing records into sector totals.
- Do not infer private-airline profitability without actual financial statements.
- Do not combine isolated airport statements into a continuous panel.
- Do not treat ADS-B/OpenSky data as passenger or schedule data.
- Do not treat total tourism arrivals as arrivals by air.

## Completion condition

The database will be ready for the full roadmap when the airline-route panel, fare panel, actual financial and cost data, financing definitions, airport panel, capacity/utilization variables, and harmonized international benchmarks have been acquired and validated.
