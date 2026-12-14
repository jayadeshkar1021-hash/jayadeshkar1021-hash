# Order Cancellation Reduction: Food Delivery

![Cancellations](https://img.shields.io/badge/Order%20cancellations-%E2%88%929%25-0F766E)
![Duration](https://img.shields.io/badge/Duration-3%20months-14213D)
![Method](https://img.shields.io/badge/Method-DMAIC-14213D)
![Domain](https://img.shields.io/badge/Domain-Quick%20commerce-0A66C2)

## Executive Summary
A quick commerce platform delivered hot meals to passengers on trains. Each train stopped at a station for only about **5 minutes or more**, so the restaurant, the delivery partner and the passenger all had to be synchronized to the train's arrival. When they were not, orders were cancelled, customers were disappointed and the platform paid a penalty to the railway partner for every cancellation. Over 3 months I ran a DMAIC project: mapped the As-Is handoff flow in BPMN, found the root causes with a fishbone analysis, and redesigned the flow with prep-time SLAs, time-boxed rider arrival, early passenger contact, station entry SOPs, automated alerts and live train-tracking buffers. Order cancellations fell by **9%**.

| | |
|---|---|
| **Domain** | Quick commerce, railway in-transit meal delivery |
| **My role** | Process owner: mapped the As-Is and To-Be flows, analysed root causes, designed the workflow changes and aligned the teams |
| **Duration** | 3 months |
| **Methods** | DMAIC, Fishbone (Ishikawa) root cause analysis, BPMN As-Is / To-Be mapping, SOP design |
| **Teams** | Restaurant Operations, Fleet / Rider Operations, Product / Tech |

*Company and partner names are left out on purpose. Metrics are shown as percentages, not raw order volumes.*

---

## 1. Context and problem
Only food orders were delivered, and trains halted at each station for a limited time (5 minutes or more). A delivery had to be completed inside that window, so a delay at any step could make the handoff fail.

**Cancellation drivers**
- Platform or coach mismatch
- Delays in rider entry or gate access at the station
- Restaurant preparation delays
- Customer not responding
- Runner shortage: only **one runner at each station**

**Core operational bottlenecks**
- Unclear station drop-off points
- Waiting too long to contact the passenger
- Rigid app timers
- Only one runner per station

**Business impact:** every cancellation also carried a **penalty paid to the railway partner**, so cancellations hurt both customer experience and cost.

**Problem statement:** *Orders were being cancelled at the station handoff because the restaurant, the rider and the passenger were not synchronized to the train's arrival.*

## 2. Approach (DMAIC)

```mermaid
flowchart LR
    D["DEFINE<br/>cancellation problem,<br/>halt-time constraint"] --> M["MEASURE<br/>cancellation drivers,<br/>rider tracking"] --> A["ANALYZE<br/>BPMN As-Is,<br/>Fishbone RCA"] --> I["IMPROVE<br/>workflow, SOP,<br/>alerts"] --> C["CONTROL<br/>tracking, internal<br/>escalation groups"]
```

| Phase | What I did |
|---|---|
| **Define** | Defined the problem around the short station halt and the cost of each cancellation. |
| **Measure** | Listed the main cancellation drivers and used **delivery partner movement tracking** to see how riders reached the station. |
| **Analyze** | Drew the **As-Is BPMN flow** and used a **fishbone** to find root causes (see below). |
| **Improve** | Redesigned the handoff flow with new rider, restaurant, station and system changes. |
| **Control** | Kept tracking rider movement and set up internal groups for quick help when a problem came up. |

## 3. Root cause analysis (Fishbone)

```mermaid
flowchart LR
    R1["RESTAURANT<br/>Preparation delays"] --> E(("Order<br/>cancelled"))
    R2["DELIVERY PARTNER<br/>Late entry or gate access<br/>One runner per station"] --> E
    R3["PASSENGER<br/>Not responding<br/>Platform or coach mismatch"] --> E
    R4["PROCESS AND APP<br/>Unclear drop-off points<br/>Late passenger contact<br/>Rigid app timers"] --> E
```

## 4. As-Is vs To-Be handoff flow

**As-Is**
```mermaid
flowchart LR
    A1["Order placed<br/>for a train"] --> A2["Restaurant prepares<br/>(delays, no penalty)"] --> A3["Rider heads to<br/>station, no time box"] --> A4["Unclear drop-off point,<br/>gate access delay"] --> A5["Passenger contacted late,<br/>may not respond"] --> A6["Handoff fails,<br/>order cancelled"]
```

**To-Be**
```mermaid
flowchart LR
    B1["Order placed<br/>for a train"] --> B2["Restaurant packs<br/>within SLA"] --> B3["Rider arrives<br/>5 min before ETA"] --> B4["Passenger pre-called<br/>at previous station"] --> B5["Dedicated entry,<br/>parking and kiosk"] --> B6["Handoff in the<br/>train halt window"]
```

The To-Be flow time-boxes three events so they line up: the train's ETA, the restaurant's prep time and the rider's arrival.

## 5. Improvements implemented

| Area | Change |
|---|---|
| **Restaurant** | Food must be packed **within the agreed SLA**. If the restaurant is late, **delay charges** apply. |
| **Delivery partners** | Riders must **arrive 5 minutes before the train ETA**, and their **movement is tracked** to check this. |
| **Passenger contact** | The passenger is **pre-called at the previous station**. |
| **Station operations** | **Dedicated station parking and entry SOPs**, and a **kiosk** at the station. |
| **Runner shortage** | When there are more deliveries, **pickers also deliver on the platform** together with the runner. |
| **System and app** (with Operations and Product) | New **triggers and automated IVR / SMS alerts**, **live train-tracking buffers** and **internal groups** for fast help during problems. |

## 6. Stakeholders

| Team | Role |
|---|---|
| **Restaurant Operations** | Prep-time SLA and delay charges |
| **Fleet / Rider Operations** | Arrival rule, station entry SOPs, movement tracking, platform delivery with pickers |
| **Product / Tech** | Triggers, IVR and SMS alerts, live train-tracking buffers |
| **Me** | Process mapping, root cause analysis, workflow design and alignment across teams |

## 7. Results

| Metric | Result |
|---|---|
| Order cancellations | **-9%** |
| Duration | 3 months |

Fewer cancellations also meant fewer penalties paid to the railway partner.

## 8. Corner cases and how the SOP handles them

| Corner case | How it is handled |
|---|---|
| Restaurant is late | The prep-time SLA applies and delay charges are payable |
| Rider is late or gets stuck at the gate | The arrival-before-ETA rule, tracking and the station entry SOP reduce this; internal groups give quick help |
| Train arrives earlier or later than planned | Live train-tracking buffers adjust the timing |
| Passenger is not responding | Pre-call at the previous station, plus automated IVR and SMS alerts |
| Platform or coach is different from the order | Confirm the details during the pre-call and alerts, so the handoff goes to the right place |
| Many orders at one station | Pickers deliver on the platform along with the runner |
| Problem during a delivery | Internal groups let teams ask for help immediately |


## 10. Key learnings
- When a delivery window is tiny, synchronizing every step to one anchor (the train's ETA) matters more than speeding up any single step.
- Tracking real rider movement shows delays that reports do not.
- Small station-level SOPs (entry, parking, kiosk) remove a lot of friction at the handoff.
- Alerts and buffers help only when the restaurant, riders and passengers also follow clear rules.

## 11. Skills demonstrated
`DMAIC` `Fishbone / Root Cause Analysis` `BPMN As-Is / To-Be Mapping` `Workflow Redesign` `SOP Design` `SLA Management` `Last-Mile Delivery Operations` `Stakeholder Management` `Cross-functional Delivery`

---
[← All projects](../README.md) · [Back to my profile](https://github.com/jayadeshkar1021-hash)
