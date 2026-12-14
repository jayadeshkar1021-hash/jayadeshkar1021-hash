# SOP Standardization

![Issue types](https://img.shields.io/badge/Issue%20types-185%20%E2%86%92%2085-0F766E)
![Categories](https://img.shields.io/badge/Categories-7-0F766E)
![Target](https://img.shields.io/badge/Target%20100-beaten-0F766E)
![Duration](https://img.shields.io/badge/Duration-6%20weeks-14213D)
![Method](https://img.shields.io/badge/Method-BPMN%20As--Is%20%2F%20To--Be-14213D)
![Domain](https://img.shields.io/badge/Domain-E--commerce-0A66C2)

## Project Overview
Seller SOPs had **185 issue types** that were mixed together with no clear structure. Agents spent a long time searching, and **30 out of 100 sampled tickets were tagged incorrectly**. I mapped the As-Is flow in BPMN, found the pain points, grouped the issue types into categories, kept the issue types that carry the most incident flow, and re-engineered every category in a To-Be flow. The result is a fully sorted SOP with **7 categories and 85 issue types**, 15 fewer than the target of 100. I worked with Operations, Training and Quality to roll it out and monitor it over 6 weeks.

| | |
|---|---|
| **Domain** | E-commerce, seller support |
| **My role** | Mapped the As-Is and To-Be flows, selected and grouped the issue types, redesigned the content, and checked tagging and numbers myself for 4 weeks |
| **Duration** | 6 weeks (2 mapping, 2 implementation, 2 control) |
| **Methods** | BPMN As-Is / To-Be mapping, process re-engineering, categorization, incident-flow analysis (Pareto), SOP redesign |
| **Tools** | Lucidchart (BPMN), Excel / Google Sheets |

---

## 1. Context and problem
Agents use the SOP to pick the right issue type for every seller query. With 185 issue types mixed together, it was hard to find the right one. This caused:

- **Long search time:** agents scrolled and searched to find the right issue type
- **Incorrect tagging:** similar and overlapping issue types led to wrong choices
- **Data fluctuation:** inconsistent tagging made reports unreliable
- **Confusing manual search:** no clear grouping to guide the search
- **Decision fatigue:** too many choices for every query

**Problem statement:** *Seller SOPs had 185 overlapping issue types that were mixed together, making them hard to use and causing incorrect tagging and unreliable data.*

## 2. Baseline and target

| Measure | Baseline |
|---|---|
| Issue types | **185**, overlapping and mixed |
| Target | 100 |
| Tagging quality | **30 out of 100** sampled tickets were tagged incorrectly (30% error rate) |

## 3. Timeline

| Phase | Duration | What happened |
|---|---|---|
| **Mapping** | 2 weeks | As-Is BPMN flow, pain points, tagging sample, categorization, issue type selection, To-Be design |
| **Implementation** | 2 weeks | Redesigned SOP content, training of agents with the Training team |
| **Control** | 2 weeks | Daily huddles, dip checks, tagging and numbers checks |

```mermaid
flowchart LR
    M["MAPPING<br/>2 weeks"] --> I["IMPLEMENTATION<br/>2 weeks"] --> C["CONTROL<br/>2 weeks"]
```

## 4. Approach

| Step | What I did |
|---|---|
| **1. Map the As-Is** | Drew the current flow in **BPMN (Lucidchart)** to see how agents search for and choose an issue type, and where it breaks down. |
| **2. Measure the problem** | Sampled 100 tickets and found 30 tagged incorrectly. Listed the pain points: long search time, incorrect tagging, data fluctuation, confusing search, decision fatigue. |
| **3. Group into categories** | Sorted the issue types into business categories (see below). |
| **4. Select the issue types** | Chose which issue types to keep **based on incident flow**. Within each category I created, I kept the issue types that together covered **more than 50% of that category's incident flow**, and consolidated the overlapping ones. |
| **5. Design the To-Be** | Re-engineered **every category** in a To-Be BPMN flow so each query has one clear path. |
| **6. Redesign the content** | Rewrote the SOP content for the remaining issue types. |

**The 7 categories**

```mermaid
flowchart LR
    S["Seller SOP<br/>85 issue types"] --- A["TDS"]
    S --- B["TCS"]
    S --- C["GST"]
    S --- D["Payment related issues"]
    S --- E["Fee related issues"]
    S --- F["Invoice and Reports"]
    S --- G["Rate card"]
```

## 5. Before and after

```mermaid
flowchart LR
    subgraph AsIs["AS-IS"]
        A1["Query arrives"] --> A2["Search 185 mixed<br/>issue types manually"] --> A3["Overlapping options,<br/>decision fatigue"] --> A4["Incorrect tag<br/>(30 in 100)"] --> A5["Unreliable data"]
    end
    subgraph ToBe["TO-BE"]
        B1["Query arrives"] --> B2["Pick 1 of 7<br/>categories"] --> B3["Choose from the<br/>85 issue types"] --> B4["Correct tag"] --> B5["Reliable data"]
    end
```

| Problem before | How the redesign addresses it |
|---|---|
| Long search time | Agents start from 7 clear categories instead of one long list |
| Incorrect tagging | Overlapping issue types were consolidated, so each query has one right choice |
| Data fluctuation | Consistent, non-overlapping tags give more reliable reporting |
| Confusing manual search | Every issue type now sits under a clear category |
| Decision fatigue | 85 choices instead of 185, grouped by category |

## 6. Control and stakeholders
I worked with **Operations, Training and Quality** so the change could be monitored and agents trained properly.

| Team | Role |
|---|---|
| **Operations / partner teams** | Ran **daily huddles** on the new SOP with agents |
| **Training** | Trained agents, and trainers ran **dip checks for 6 weeks** |
| **Quality** | Monitored tagging quality |
| **Me** | **Checked tagging and numbers myself for 4 weeks** |

## 7. Results

![Results](sop-results.png)

| Metric | Before | After |
|---|---|---|
| Issue types | 185 | **85** (-54%) |
| vs target of 100 | n/a | **15 below target** |
| Structure | Mixed, overlapping | **7 categories, fully sorted** |
| Total time | n/a | 6 weeks |

## 8. Key learnings
- Mapping the As-Is first shows exactly where agents lose time and make mistakes.
- Sampling real tickets (30 in 100 wrongly tagged) gives a baseline that proves the problem.
- Selecting issue types by each category's incident flow (more than 50%) keeps the SOP focused on what agents use most.
- Daily huddles, dip checks and my own checks keep the new structure in use after launch.

## 9. Skills demonstrated
`BPMN` `As-Is / To-Be Mapping` `Business Process Re-engineering` `Pareto / Flow Analysis` `SOP Design` `Process Standardization` `Training and Control` `Stakeholder Management`

---
[← All projects](../README.md) · [Back to my profile](https://github.com/jayadeshkar1021-hash)
