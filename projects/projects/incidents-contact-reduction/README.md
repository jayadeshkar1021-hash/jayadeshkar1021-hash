# Incidents and Contact Reduction

![Contacts](https://img.shields.io/badge/Contacts-%E2%88%9228%25-0F766E)
![CPI](https://img.shields.io/badge/Contacts%20per%20incident-1.50%20%E2%86%92%201.21-0F766E)
![Incidents](https://img.shields.io/badge/Incidents-%E2%88%9211%25-0F766E)
![SSAT](https://img.shields.io/badge/SSAT-60%25%20%E2%86%92%2072%25-0F766E)
![Duration](https://img.shields.io/badge/Duration-8--10%20weeks-14213D)
![Method](https://img.shields.io/badge/Method-DMAIC-14213D)
![Domain](https://img.shields.io/badge/Domain-E--commerce-0A66C2)

## In one minute
Sellers were raising the same incidents again and again, which pushed up incidents and contacts and hurt seller satisfaction. I ran an end-to-end DMAIC project: pulled and validated the data, used Pareto to find the 10 issue types behind **70% of incidents**, listened to sellers through VoC and ticket audits, found root causes across people, process, product and data, and fixed them through SOP, help centre and product changes. In 8 to 10 weeks, seller contacts fell **28%** (40,500 to 29,000), contacts per incident dropped from **1.50 to 1.21**, and seller satisfaction (SSAT) rose from **60% to 72%**.

| | |
|---|---|
| **Domain** | E-commerce, seller support |
| **My role** | Project owner. I ran every step from Define to Audit myself and worked with stakeholders for validation and rollout. |
| **Duration** | 8 to 10 weeks |
| **Methods** | DMAIC, Pareto, SIPOC, VoC to CTQ, ticket audits, VSM, Fishbone (RCA), Control charts |
| **Tools** | Flipkart SQL tool, Excel / Google Sheets, Power BI |

---

## 1. Context and problem
Sellers depend on support to resolve issues about money (settlements, fees, invoices) and logistics (returns, weight disputes). When an issue is not resolved properly the first time, the seller follows up again. Repeat follow-ups raised incident and contact volumes, **breached our metrics** and increased **seller dissatisfaction**.

**Problem statement:** *Repeat seller incidents and follow-up contacts increased and breached targets, causing seller dissatisfaction.*

## 2. How the metrics are calculated

| Metric | Definition |
|---|---|
| **Contacts** | Incidents raised **+** repeated follow-ups on the same incident |
| **Unique incidents** | Number of distinct incidents raised |
| **Contacts per incident (CPI)** | Contacts ÷ unique incidents |
| **SSAT** | Seller satisfaction score from seller feedback |

**Example (baseline):** 40,500 contacts ÷ 27,000 unique incidents = **1.50 contacts per incident**.

## 3. Timeline

| Phase | Duration | Output |
|---|---|---|
| **Define** | 3 weeks | Problem statement, SIPOC, VoC themes, CTQs |
| **Measure** | 1 week | Validated data and baseline |
| **Analyze** | 1 week | Pareto, VSM, Fishbone RCA |
| **Improve** | 2 weeks | SOP, help centre and product changes |
| **Control** | 2 to 3 weeks | Daily tracking, control charts, post-implementation audits |

```mermaid
flowchart LR
    D["DEFINE<br/>3 weeks"] --> M["MEASURE<br/>1 week"] --> A["ANALYZE<br/>1 week"] --> I["IMPROVE<br/>2 weeks"] --> C["CONTROL<br/>2-3 weeks"]
```

---

## 4. Define
- **SIPOC:** mapped suppliers, inputs, the seller support process, outputs and customers to agree the scope.
- **Voice of the Customer (VoC):** collected what sellers complained about through audits and ticket scrubbing. The themes were: **settlement queries, fees, returns, weight issues and invoices.**
- **VoC to CTQ:** converted each complaint into a Critical-to-Quality requirement.

| What sellers said (VoC) | Critical-to-Quality (CTQ) |
|---|---|
| "My settlement does not match, and I keep chasing" | Settlement queries are resolved correctly on the first contact, within the defined TAT |
| "I was charged an incorrect fee" | Incorrect fee queries are checked and corrected accurately the first time, with a clear explanation |
| "My return is stuck or incorrectly handled" | Return queries follow one standard, correct resolution path |
| "The weight on my shipment is wrong" | Weight disputes are resolved with the exact steps and evidence required |
| "I cannot find or download my invoice" | Invoice queries get the right answer or link immediately |
| "I did not know where to look" | Sellers can find the answer in the help centre without raising an incident |

## 5. Measure
- Extracted incident and contact data with Flipkart's SQL tool.
- **Validated the numbers** with stakeholders before using them.
- Used **Pareto** on issue types: the **top 10 issue types account for 70% of incidents**, led by settlement queries, fees, returns, weight issues and invoices.

```mermaid
pie showData
    title Share of incidents
    "Top 10 issue types" : 70
    "All other issue types" : 30
```

**Baseline**

| Metric | Baseline |
|---|---|
| Seller contacts | 40,500 |
| Unique incidents | 27,000 |
| Contacts per incident | 1.50 |
| SSAT | 60% |

## 6. Analyze
- **Ticket audits:** audited **50+ tickets for each of the 10 issue types** to see why sellers came back.
- **VSM:** mapped the process end to end to find waiting time, hand-offs and rework.
- **Fishbone (root cause analysis)** across four areas:

```mermaid
flowchart LR
    P1["PEOPLE<br/>SOP adherence<br/>Resources not used"] --> E(("Repeat<br/>incidents and<br/>contacts"))
    P2["PROCESS<br/>Process gaps<br/>Outdated tool links<br/>POCs not updated"] --> E
    P3["PRODUCT<br/>Dashboard issues"] --> E
    P4["DATA<br/>Wrong ticket<br/>counting pattern"] --> E
```

| Area | Root cause found |
|---|---|
| **People** | SOPs were not followed consistently, and available resources were not used. |
| **Process** | Gaps in the process, outdated tool links and out-of-date POC (point of contact) lists. |
| **Product** | Dashboard problems that needed fixes. |
| **Data** | A counting error: the **first incident was being counted as the first contact**, which is wrong. This distorted the contact metric. |

**Key insight:** part of the problem was in how we measured contacts, not only in how we handled them. Fixing the counting pattern gave a true picture before any improvement was judged.

## 7. Improve
I took the findings to **product, accounting, settlement, vendors, operations, quality and training**, agreed the actions and implemented them through three channels.

| Channel | What changed |
|---|---|
| **SOP changes** | Removed **non-value-add validations**, **rearranged steps** as the process required, redesigned the process, set POC TATs and updated links |
| **Help centre data changes** | Rewrote the weight dispute and other knowledge articles with the exact steps sellers need, added **keywords for better search**, and updated links and outdated details |
| **Product changes** | Dashboard fixes, plus a correction to the ticket calculation pattern |

**Process redesign (simplified view)**

```mermaid
flowchart LR
    subgraph AsIs["AS-IS"]
        A1["Receive query"] --> A2["Extra validations<br/>that add no value"] --> A3["Steps out of order"] --> A4["Outdated links<br/>and POCs"] --> A5["Seller follows up again"]
    end
    subgraph ToBe["TO-BE"]
        B1["Receive query"] --> B2["Only required<br/>validations"] --> B3["Steps in the<br/>right order"] --> B4["Updated links and<br/>POCs with TAT"] --> B5["Resolved first time"]
    end
```

## 8. Control
- Tracked tickets **daily for the first 4 weeks**, working with partners, trainers and quality teams.
- Followed the metrics on **control charts** to confirm the improvement was real and stable.
- Ran **post-implementation audits** and **shared feedback with all stakeholders**.
- **Quality, training, operations and vendors** were closely involved through the control phase.

---

## 9. Stakeholders

| Team | Involvement |
|---|---|
| **Product** | Validation, dashboard fixes |
| **Accounting and Settlement** | Validation of findings on settlement, fees and invoice queries |
| **Vendors** | Alignment and control phase |
| **Operations** | Implementation and control phase |
| **Quality** | Audits and control phase |
| **Training** | Rollout of SOP and process changes, control phase |

---

## 10. Results

![Results before and after](incidents-results.png)

| Metric | Before | After | Change |
|---|---|---|---|
| Seller contacts | 40,500 | 29,000 | **-28%** |
| Unique incidents | 27,000 | 24,000 | **-11%** |
| Contacts per incident | 1.50 | 1.21 | **-19%** |
| Seller satisfaction (SSAT) | 60% | 72% | **+12 points** |

## 11. Key learnings
- A Pareto cut of issue types shows that a few causes drive most of the volume, so effort goes where it matters.
- Audits of real tickets reveal causes that dashboards hide.
- Check how a metric is **calculated** before you try to improve it. The counting pattern was wrong.
- Removing steps that add no value is as important as adding new ones.
- Fixes stick when the SOPs, help centre content and product are changed together, and when quality, training, operations and vendors are involved through the control phase.

## 12. Skills demonstrated
`Lean Six Sigma` `DMAIC` `Pareto Analysis` `SIPOC` `VoC / CTQ` `Ticket Audits` `Value Stream Mapping` `Fishbone / RCA` `Process Redesign` `SQL` `Control Charts` `SOP Design` `Knowledge Management` `Stakeholder Management`

---
[← All projects](../README.md) · [Back to my profile](https://github.com/jayadeshkar1021-hash)
