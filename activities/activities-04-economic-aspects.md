# Economic aspects

## Activity 1: CAPEX or OPEX?

Classify the costs of a hybrid TN/NTN service. Some items may be debatable.
For each item, mark CAPEX, OPEX, or **depends**. For items marked depends, state what fact or accounting policy determines the treatment. Also identify the likely cost driver (one-off, annual, per site, per satellite, per subscriber, per GB, etc.).

- Satellite manufacturing for the initial constellation
- Launch and commissioning of initial satellites
- Satellite replenishment launched in year 6
- Gateway antenna, land, and civil works
- Gateway electricity and site lease
- Initial software integration with a partner's 5G Core
- Annual cloud hosting and software licence
- Spectrum auction or initial licence payment
- Annual spectrum or regulatory fee
- Customer terminal supplied to each new subscriber
- Terminal repair and replacement under warranty
- One-time customer acquisition campaign
- Sales commission paid for each activated subscriber
- Customer care staff and call-centre operations
- Capacity reservation on a leased satellite network
- Usage-based charge for traffic carried on that network
- Network operations centre set-up
- Network operations centre staffing

$$
\pagebreak
$$

## Activity 2: Is a LEO constellation investable? Spreadsheet model for investors

You are an analyst preparing an investment case for a LEO broadband operator with its own constellation and gateways, in the style of a Starlink- or Kuiper-like business. You are not estimating either provider's actual confidential economics. Build a transparent, hypothetical model and distinguish sourced public facts from your assumptions. Students may use public information to inform ranges for constellation size, launches, subscriber growth, retail prices, and capacity, but must label estimates and projections separately from verified facts.

### Spreadsheet structure

Create an `Inputs`, `Annual model`, and `Dashboard` sheet. Use a 10-year horizon and EUR or USD consistently. Make the key assumptions editable and add a source/rationale column. Include at least low, base, and high cases. Treat the opening fleet as an initial investment in year 0 (operational satellites × manufacturing and launch cost per satellite). Model satellite manufacturing and launch as CAPEX, satellite replenishment as recurring CAPEX in the years incurred, and ongoing operation as OPEX.

Suggested inputs (the ranges are prompts for scenario design, not claims about a named operator):

| Input | Suggested base assumption | Sensitivity to include |
|:---|---:|:---|
| Discount rate | 10% | 7% / 15% |
| Satellites operational at start | 5,000 | 3,000 / 8,000 |
| Manufacturing cost per satellite | $0.7m | $0.4m / $1.2m |
| Launch and deployment cost per satellite | $0.7m | $0.3m / $1.5m |
| Satellite service life / replacement cycle | 5 years | 4 / 7 years |
| Usable capacity per satellite | 50 Gbps | 30 / 100 Gbps |
| Annual gateway, core, and network expansion CAPEX | $1.0bn | $0.5bn / $2.0bn |
| Fixed annual network operations OPEX | $2.0bn | $1.0bn / $4.0bn |
| Addressable households in served markets | 100m | 50m / 200m |
| Ending active subscribers in year 1 / year 10 | 2m / 20m | interpolate low/base/high paths; targets are after churn |
| Monthly retail ARPU | $70 | $50 / $90 |
| Annual churn | 12% | 6% / 25% |
| Customer acquisition cost (CAC) | $180 | $100 / $300 |
| Terminal subsidy per new customer | $250 | $100 / $400 |
| Variable support, billing, and service cost per user-month | $5 | $2 / $10 |

Some relevant definitions:

- **Annual churn rate** is the fraction of active subscribers lost each year.

For each year calculate:

- Satellites launched to meet growth and replace the portion reaching end of life; calculate satellite manufacturing and launch CAPEX separately.
- Churned customers and ending active customers. Treat the year 1 and year 10 subscriber figures as **ending active-user targets after churn**; interpolate an ending-user target for each intervening year. Calculate gross new additions as `ending target - (opening active users × (1 - annual churn))`. This uses churn to determine required acquisitions without subtracting churn twice.
- Revenue = average active customers × monthly ARPU × 12.
- Capacity check: estimate annual or busy-hour demand using a stated traffic assumption and compare it with usable constellation capacity. Flag when additional satellite CAPEX is required.
- CAC and terminal subsidy for new customers.
- Fixed OPEX, annual satellite and ground-segment CAPEX, net cash flow, discount factor, discounted cash flow, and cumulative discounted cash flow.
- NPV, discounted payback year (if reached), and break-even active subscribers.
- Cost per active subscriber-year and gross margin per subscriber.

Include initial constellation and ground-segment investment in the year it is paid. Treat operations, energy, gateway site costs, staff, cloud/core services, marketing, and customer support as OPEX. If you assume leased launch services or outsourced operations, state whether the contract is expensed or capitalized in your simplified cash-flow model.

### Investor analysis

1. Does the base case have positive NPV? When is discounted payback reached?
2. What subscriber count or ARPU is required for break-even? Does the answer change when capacity expansion is triggered?
3. Which three assumptions have the largest effect on NPV? Use a data table, scenario manager, or clearly calculated cases.
4. How do lower take-up, higher churn, more frequent satellite replacement, and higher launch costs affect the investment case?
5. What subscriber growth, price, constellation scale, or staged deployment would make the project investable?
6. Prepare a one-slide investor recommendation with the key assumptions, NPV, payback, major risk, and one decision gate before further investment.

$$
\pagebreak
$$

## Activity 3: NTN operator with leased NTN and TN networks

Your team is a new regional operator serving remote communities, roads, and coastal sites. You will lease capacity from an existing NTN provider and wholesale access/backhaul from an existing terrestrial network (TN). You own the customer relationship and service brand, but do not build a constellation or national mobile network.

Compare two offers that meet the same service promise:

| Item | Offer A: low fixed cost | Offer B: lower unit cost |
|:---|---:|---:|
| NTN onboarding, integration, and service assurance set-up (one-time) | $0.6m | $1.2m |
| TN integration, Operations Support System (OSS), Business Support System (BSS), and interconnect set-up (one-time) | $0.4m | $0.8m |
| NTN capacity reservation (annual) | $0.3m | $0.9m |
| NTN traffic charge per active subscriber-month | $18 | $10 |
| TN wholesale access/backhaul per active subscriber-month | $7 | $5 |
| NTN service activation charge per new subscriber | $20 | $12 |
| Service Level Agreement (SLA) credit / outage reserve (annual) | $0.1m | $0.15m |


### Include both CAPEX and OPEX

Set up the operation with initial CAPEX for integration, OSS/BSS work, security and compliance, launch equipment, and any subsidized customer terminals. Include annual OPEX for leased NTN/TN services, spectrum and regulatory fees, staff, cloud/core services, marketing, customer care, billing/payment fees, interconnection, maintenance, insurance, and SLA reserves. Model Customer Acquisition Costs (CAC) separately from recurring marketing where possible (i.e. separate between fixed and variable costs).

**Tip:** Work first on an annualized model for each offer

For the variable costs, use the following base commercial assumptions, then test alternatives:

| Input | Base assumption |
|:---|---:|
| Retail price per active subscriber per month | $65 |
| CAC per new subscriber (sales, channel, and campaign costs) | $140 |
| Terminal subsidy per new subscriber | $180 |
| Monthly churn | 1.5% |
| Year 1 active subscribers at year-end | 2,000 |
| Net additions in years 2–5 before churn | 3,000 per year |
| Horizon / discount rate | 5 years / 12% |

### Tasks

1. Build an annual spreadsheet for each offer. Show new, churned, and active customers, revenue, CAPEX, fixed OPEX, variable OPEX, cash flow, NPV, and discounted payback.
2. Compare the offers at the forecast subscriber levels. Calculate the subscriber volume at which Offer B's higher fixed reservation becomes cheaper than Offer A.
3. Calculate contribution margin per active subscriber before fixed OPEX, and the total subscriber level needed to cover fixed OPEX and recover initial CAPEX.
4. Test at least three risks: slower customer acquisition, higher churn, and a 20% increase in leased-network prices. Add an outage/SLA scenario and show who bears the cost.
5. Identify which costs are controllable by your operator and which are contractual or market-dependent. Propose contract terms for capacity flexibility, minimum commitments, service levels, price indexation, data access, and termination.

$$
\pagebreak
$$

## Activity 4: Discounted TCO and satellite replenishment

### Objective

See how a long analysis horizon and recurring satellite replacement change the comparison between buying capacity and owning infrastructure.

### Task

Use a 10-year spreadsheet to compare:

- **Lease case:** annual NTN capacity fees, gateway access, integration CAPEX, and operator OPEX.
- **Own case:** initial satellite and ground-segment CAPEX, annual operations OPEX, and a satellite replenishment CAPEX in years 5 and 9.

Create reasonable hypothetical costs and label them clearly. Calculate undiscounted TCO and present-value TCO at 5%, 10%, and 15%. Show the year-by-year CAPEX and OPEX separately. Calculate the annual lease price at which the two cases have equal PV(TCO).

### Discuss

1. How does the preferred option change with the discount rate and project lifetime?
2. What happens if replenishment is delayed, costs more, or is unnecessary within the horizon?
3. Which costs are not captured by a simple per-satellite cost (e.g., launch cadence, insurance, ground systems, spectrum, capacity utilization, and end-of-life disposal)?
4. Why can a leased service have lower entry cost but greater long-term exposure to price and supplier risk?

$$
\pagebreak
$$


## Activity 5: Break-even and unit economics across service mixes

A hybrid operator can sell residential broadband, maritime connectivity, and IoT connectivity. The services share some gateway, core, and support costs, but differ in ARPU, traffic, equipment, and customer acquisition cost.

Create a unit-economics table and a 5-year cash-flow model for at least three customer segments. For each segment estimate:

- Monthly revenue per customer and expected lifetime.
- Monthly network lease and traffic costs.
- Terminal and installation costs, CAC, payment fees, and customer support.
- Contribution margin and customer lifetime value (state the method and assumptions).
- Break-even customers for the shared fixed-cost base.

Compare a single-segment launch with a mixed portfolio. Test whether a high-ARPU segment can subsidize a lower-ARPU rural or IoT service without making the whole business fragile. Include a downside case with half the forecast take-up.
