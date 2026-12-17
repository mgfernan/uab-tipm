# Energy efficiency and traffic routing

## Scenario

You are operating a hybrid terrestrial network (TN) and non-terrestrial network (NTN) that serves a rural area. The TN is a single gNB site with limited backhaul; the NTN is a LEO satellite service whose user terminals and gateways are part of the energy budget. During a one-hour busy period, users request **100 GB** of successfully delivered traffic (about 222 Mbit/s on average). You can route traffic over TN, NTN, or split it between them.

The operator must keep total energy use at or below **1.0 kWh** (1,000 Wh) during the hour. The TN path can carry at most **60 GB** during this period because of its backhaul. For this exercise, assume both energy-efficiency values apply to successfully delivered traffic.

| Network | Energy efficiency | Capacity this hour |
|---|---:|---:|
| TN | 0.75 Mbit/J | 60 GB |
| NTN | 0.36 Mbit/J | 100 GB |

The TN value is a peak radio-access figure for a gNB (about 1 Gbit/s at 1–2 kW). The NTN value is the satellite-level efficiency once realistic utilisation and the ground segment (user terminals and gateways) are included (see the session slides).

Use decimal units: **1 GB = 1,000 MB = 8,000 Mbit**, **1 Wh = 3,600 J** and **1 kWh = 1,000 Wh**. In Excel, make an input table and a traffic split table. Vary $x$ from 0 to 60 GB; the traffic routed over NTN is $100-x$ GB.

Useful formulas:

$$
E_{J} = \frac{\text{delivered data (Mbit)}}{EE\ (\text{Mbit/J})}
$$

$$
E_{Wh} = \frac{E_J}{3{,}600}
$$

## Problem 1 — Energy per GB

Assume energy scales linearly with delivered traffic. Calculate the energy required to deliver 1 GB over each network in Wh/GB. Call these values $a_{TN}$ and $a_{NTN}$. Which path uses less energy per GB? By what factor?

**Note**: Store these values as they will be the linear energy coefficients for the next problems.

## Problem 2 — Test single-network routing

The linear model assumes a constant energy cost per GB. A more realistic simplified model can add a quadratic load penalty: energy rises faster as traffic approaches a network's capacity. Therefore, we will use a quadratic model for energy consumption of TN ($E_{TN}$) and NTN ($E_{NTN}$) traffic. The quadratic model is:

$$
\begin{aligned}
E_{TN} &= a_{TN}\,x + b_{TN}\,x^2 \quad [\text{Wh}] \\
E_{NTN} &= a_{NTN}\,y + b_{NTN}\,y^2 \quad [\text{Wh}]
\end{aligned}
$$

where $x$ is the traffic over TN and $y$ is the traffic over NTN, both in GB. The $b$ coefficients are the quadratic load-penalty coefficients. They represent the extra energy associated with operating at higher load, such as increased resource activation, congestion, and retransmissions as capacity is approached. The following values are proposed for this exercise onwards:

| Coefficient | Proposed value | Units | Rationale |
|---|---:|---|---|
| $b_{TN}$ | 0.20 | Wh/GB$^2$ | TN's quadratic load penalty. The single site and its backhaul saturate quickly, so each additional GB becomes increasingly costly. |
| $b_{NTN}$ | 0.05 | Wh/GB$^2$ | NTN's quadratic load penalty. The satellite beam has more capacity, so its penalty grows more slowly. |

Using your $a_{TN}$ and $a_{NTN}$ values from Problem 1 and the $b$ coefficients in the table above, calculate the total energy for routing all 100 GB over TN and all 100 GB over NTN. For each option, check the capacity limit and the 1.0 kWh threshold. Which single-network option, if any, is feasible?

**Note**: the all-TN energy is computed only to show the effect of the load penalty: the model has no physical meaning beyond the TN capacity.

## Problem 3 — Find the minimum-energy feasible split

Use a spreadsheet to vary $x$ from 0 to 60 GB, with NTN traffic equal to $100-x$ and address the following points:

-  Calculate TN and NTN energy using the quadratic expressions from Problem 2. Find the split that: (a) delivers all 100 GB, (b) respects both networks' capacity limits, and (c) uses the least energy and respects the energy limit.

- Can you derive the analytical (closed-form) expression of the minimum-energy split? Does it agree with the results you found using a spreadsheet?

## Problem 4 — Trade energy for latency

A service commitment now requires at least **50 GB** to use TN to meet a latency target. Find the lowest-energy split that satisfies this requirement.

1. Does this split meet the 1.0 kWh sustainability threshold?
2. How much more energy does it use than the minimum-energy split from Problem 3?
3. How much energy headroom remains below the threshold?

## Answer key

Energy per GB before the load penalty is approximately **2.96 Wh/GB over TN** and **6.17 Wh/GB over NTN**. TN needs about **2.08 times less energy per GB** at baseline under the exercise assumptions.

For 100 GB, all-TN routing would use approximately **2,296.3 Wh**, and it also violates TN's 60 GB capacity limit. All-NTN routing would use approximately **1,117.3 Wh**: it respects NTN's 100 GB capacity but exceeds the 1.0 kWh threshold by about 117 Wh. **Neither single-network option is feasible**, so the operator must split traffic.

The minimum occurs at approximately **26.42 GB TN / 73.58 GB NTN**, using about **942.8 Wh** and leaving about **57.2 Wh** of headroom (with a 1 GB step in Excel: 26 GB TN, 942.8 Wh). The continuous minimum follows from setting the derivative of the total energy to zero, which equalises the marginal energy of both paths:

$$
a_{TN} + 2b_{TN}x = a_{NTN} + 2b_{NTN}(100-x) \;\Rightarrow\; x^* = \frac{10 + a_{NTN} - a_{TN}}{0.5} \approx 26.4\ \text{GB}
$$

In Excel, students can find it by comparing the traffic-split rows or using Solver. Ignoring the linear terms gives $x^*=20$ GB: the 2.08× efficiency advantage of TN pulls about 6.4 GB towards TN. The linear terms account for about 532 Wh of the 943 Wh, so both the efficiency values and the load penalties shape the answer.

With the latency commitment of at least 50 GB on TN, the minimum-energy eligible split is **50 GB TN / 50 GB NTN** (the energy is convex and its unconstrained minimum lies below 50 GB, so the constraint binds). It uses approximately **1,081.8 Wh**, exceeding the cap by about **81.8 Wh**. Compared with the unconstrained minimum, this routing requirement adds about **139.0 Wh** (+15 %). If the operator keeps 50 GB on TN, the energy cap allows approximately **42.4 GB** on NTN, for total delivery of about **92.4 GB**; about **7.6 GB** must be deferred or reduced.

