# Order Cancellation Reduction: In-Transit Meal Delivery

![Cancellation rate](https://img.shields.io/badge/Cancellation%20rate-69%25%20%E2%86%92%2023%25-0F766E)
![On time](https://img.shields.io/badge/Riders%205%2B%20min%20early-29%25%20%E2%86%92%2089%25-0F766E)
![SLA](https://img.shields.io/badge/Packed%20within%20SLA-82%25%20%E2%86%92%2089%25-0F766E)
![CSAT](https://img.shields.io/badge/CSAT-%2B38%25-0F766E)
![Duration](https://img.shields.io/badge/Duration-3%20months-14213D)
![Method](https://img.shields.io/badge/Method-DMAIC-14213D)
![Domain](https://img.shields.io/badge/Domain-Quick%20commerce-0A66C2)

## Executive Summary
A quick commerce platform delivered meals to passengers on trains. Each train stopped at a station for about **5 minutes**, and the handoff had to be done within **3 minutes**, so the restaurant, the rider and the passenger all had to be synchronized to the train's arrival. When they were not, **69% of orders were cancelled**, and the platform paid a penalty to the railway partner for each cancellation. The biggest drivers were riders arriving late or facing gate access delays (**29%**), no runner being available (**16%**), restaurant prep delays (**13%**) and customers not responding (**11%**). Over 3 months, starting with a pilot at one metro station, I mapped the As-Is flow in BPMN, found root causes with a fishbone and redesigned the handoff. The cancellation rate fell from **69% to 23%**, riders reaching the station at least 5 minutes before the train rose from **29% to 89%**, orders packed within SLA rose from **87% to 94%**, customers not responding fell from **11% to 3-4%**, and CSAT rose by **38%**.

| | |
|---|---|
| **Domain** | Quick commerce, railway in-transit meal delivery |
| **My role** | Process owner: mapped the As-Is and To-Be flows, analysed root causes, designed the workflow changes and aligned the teams |
| **Duration** | 3 months, starting with a pilot at one metro station |
| **Methods** | DMAIC, Pareto of cancellation drivers, Fishbone (Ishikawa) root cause analysis, BPMN As-Is / To-Be mapping, SOP design |
| **Teams** | Restaurant Operations, Fleet / Rider Operations, Product / Tech |

*Company and partner names are left out on purpose. Metrics are shown as percentages, not raw order volumes.*

---

## 1. Context and problem
Only food orders were delivered. Trains halted for about **5 minutes**, and the handoff had to be completed within **3 minutes**, so a delay at any step could make it fail. Riders were arriving **6 to 20 minutes late**, and only **29%** reached the station at least 5 minutes before the train.

**Business impact:** every cancellation carried a **penalty paid to the railway partner**, so cancellations hurt both customer experience and cost.

**Problem statement:** *69% of orders were cancelled because the restaurant, the rider and the passenger were not synchronized to the train's short halt.*

## 2. Baseline: what drove the cancellations

![Cancellation drivers](cancellation-drivers.png)

| Cancellation driver | Contribution | Root issue |
|---|---|---|
| **Rider late or gate access delay** | **29%** | Riders arrived late, with delays getting through the station entry |
| **No runner available** | **16%** | Only one runner at each station |
| **Restaurant prep delay** | **13%** | Food not ready when the rider needed it |
| **Customer not responding** | **11%** | Passenger contacted too late |
| **Platform or coach mismatch** | **3%** | Wrong platform or coach details |

**Where it broke:** about **30%** of cancellations happened at the **final handoff** at the station.

**Other bottlenecks:** unclear station drop-off points and rigid app timers.

## 3. Approach (DMAIC)

```mermaid
flowchart LR
    D["DEFINE<br/>69% cancellations,<br/>5-min halt"] --> M["MEASURE<br/>driver breakdown,<br/>rider tracking"] --> A["ANALYZE<br/>BPMN As-Is,<br/>Fishbone RCA"] --> I["IMPROVE<br/>pilot at one metro<br/>station, then scale"] --> C["CONTROL<br/>tracking, internal<br/>escalation groups"]
```

| Phase | What I did |
|---|---|
| **Define** | Defined the problem around the short station halt, the 3-minute handoff window and the cost of each cancellation. |
| **Measure** | Broke the 69% into five drivers and used **delivery partner movement tracking** to see how riders reached the station. |
| **Analyze** | Drew the **As-Is BPMN flow** and used a **fishbone** to find root causes. |
| **Improve** | Redesigned the handoff flow, **piloted it at one metro station** first, then rolled it out. |
| **Control** | Kept tracking rider movement and set up internal groups for quick help when a problem came up. |

## 4. Root cause analysis (Fishbone)

```mermaid
flowchart LR
    R1["RESTAURANT<br/>Preparation delays"] --> E(("Order<br/>cancelled"))
    R2["DELIVERY PARTNER<br/>Late arrival, gate access delay<br/>One runner per station"] --> E
    R3["PASSENGER<br/>Not responding<br/>Platform or coach mismatch"] --> E
    R4["PROCESS AND APP<br/>Unclear drop-off points<br/>Late passenger contact<br/>Rigid app timers"] --> E
```

## 5. As-Is vs To-Be handoff flow

**As-Is**
```mermaid
flowchart LR
    A1["Order placed<br/>for a train"] --> A2["Restaurant prepares<br/>(87% within SLA)"] --> A3["Rider heads to station<br/>6-20 min late"] --> A4["Unclear drop-off point,<br/>gate access delay"] --> A5["Passenger contacted late,<br/>may not respond"] --> A6["Handoff fails,<br/>order cancelled"]
```

**To-Be**
```mermaid
flowchart LR
    B1["Order placed<br/>for a train"] --> B2["Restaurant packs<br/>within SLA"] --> B3["Rider arrives<br/>5 min before ETA"] --> B4["Passenger pre-called<br/>at previous station"] --> B5["Dedicated entry,<br/>parking and kiosk"] --> B6["Handoff within<br/>the 3-min window"]
```

The To-Be flow time-boxes three events so they line up: the train's ETA, the restaurant's prep time and the rider's arrival.

## 6. Improvements, matched to each driver

| Driver (baseline share) | What I changed | Result |
|---|---|---|
| **Rider late or gate access (29%)** | Riders must **arrive 5 minutes before the train ETA** with **movement tracking**; **dedicated station parking and entry SOPs**; a **kiosk** at the station | Riders arriving 5+ min early: **29% to 89%**; gate access and wait time at the station down **99%** |
| **No runner available (16%)** | For trains with **6 or more orders**, **pickers also deliver on the platform** with the runner | On-time handoff improved on multi-order trains |
| **Restaurant prep delay (13%)** | Food must be packed **within the SLA**, with **delay charges** if late | Orders packed within SLA: **82% to 89%**; average prep delay down **7%** |
| **Customer not responding (11%)** | **Pre-call at the previous station**, plus **automated IVR and SMS alerts** | Not responding: **11% to 3-4%** |
| **Platform or coach mismatch (3%)** | Details confirmed during the pre-call and alerts | Handled within the same flow |
| **Train timing changes** | **Live train-tracking buffers** and **internal groups** for fast help | Fewer missed handoffs from timing shifts |

*System changes (triggers, IVR and SMS alerts, train-tracking buffers) were built with Operations and Product.*

## 7. Stakeholders

| Team | Role |
|---|---|
| **Restaurant Operations** | Prep-time SLA and delay charges |
| **Fleet / Rider Operations** | Arrival rule, station entry SOPs, movement tracking, platform delivery with pickers |
| **Product / Tech** | Triggers, IVR and SMS alerts, live train-tracking buffers |
| **Me** | Process mapping, root cause analysis, workflow design, pilot and alignment across teams |

## 8. Results

![Results before and after](cancellation-results.png)

| Metric | Before | After | Change |
|---|---|---|---|
| Order cancellation rate | 69% | **23%** | **-46 points (about -67%)** |
| Riders reaching the station 5+ min before the train | 29% | **89%** | **+60 points** |
| Orders packed within SLA | 82% | **89%** | **+7 points** |
| Customer not responding | 11% | **3-4%** | **about -65% or more** |
| Gate access and wait time at the station | n/a | n/a | **-99%** |
| Average prep delay | n/a | n/a | **-7%** |
| On-time handoff for multi-order trains | n/a | n/a | **Improved** |
| CSAT | n/a | n/a | **+38%** |

Fewer cancellations also meant fewer penalties paid to the railway partner.

## 9. Corner cases and how the SOP handles them

| Corner case | How it is handled |
|---|---|
| Restaurant is late | The prep-time SLA applies and delay charges are payable |
| Rider is late or stuck at the gate | The arrive-5-minutes-early rule, tracking and the station entry SOP; internal groups give quick help |
| Train arrives earlier or later than planned | Live train-tracking buffers adjust the timing |
| Passenger is not responding | Pre-call at the previous station, plus automated IVR and SMS alerts |
| Platform or coach is different from the order | Confirm the details during the pre-call and alerts, so the handoff goes to the right place |
| Train with 6 or more orders | Pickers deliver on the platform along with the runner |
| Handoff takes too long | The handoff must finish within the 3-minute window, so the kiosk and dedicated entry keep the rider moving |
| Problem during a delivery | Internal groups let teams ask for help immediately |


## 11. Key learnings
- When a delivery window is tiny, synchronizing every step to one anchor (the train's ETA) matters more than speeding up any single step.
- Breaking the 69% into drivers showed where to start: riders and gate access were the biggest piece.
- Piloting at one station first reduced the risk before scaling.
- Tracking real rider movement shows delays that reports do not.
- Alerts and buffers help only when the restaurant, riders and passengers also follow clear rules.

## 12. Skills demonstrated
`DMAIC` `Pareto Analysis` `Fishbone / Root Cause Analysis` `BPMN As-Is / To-Be Mapping` `Workflow Redesign` `SOP Design` `SLA Management` `Last-Mile Delivery Operations` `Pilot and Rollout` `Stakeholder Management`

---
[← All projects](../README.md) · [Back to my profile](https://github.com/jayadeshkar1021-hash)
