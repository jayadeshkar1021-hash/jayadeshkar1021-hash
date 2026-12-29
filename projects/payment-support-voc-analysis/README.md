# VOC and Ticket Analysis: Improving Payment Support

> Practice project on **synthetic (made-up) data**, prepared with AI assistance. It is not data from any company.

## Problem
Customers of a payments app contact support repeatedly. Find why, decide what to fix first and design a better flow.

**Data:** 📊 [View data](https://docs.google.com/spreadsheets/d/1vsIGeb7skl_1XSXT56vxpzhHMaqlYSIG/edit?usp=sharing), 1,500 tickets, September to November 2026.

## Summary
- **UPI payment failed, money debited** is the largest issue: 397 tickets (26.5%).
- Overall repeat contact rate is 27.0% and average rating is 2.40 out of 5.
- Overall CSAT is 11.8% (ratings of 4 or 5); the remaining 88.2% are DSAT (1 to 3).
- **Refund delayed** has the lowest CSAT (1.35%).
- 41.5% of IVR and Chatbot tickets move to an agent.
- Fix first: Refund delayed, UPI payment failed, money debited, Cashback not received.

## 1-3. Ticket analysis
**Steps (Google Sheets):** Insert > Pivot table. Rows = issue_type. Values = count of ticket_id, average of resolution_hours, average of csat_1to5. CSAT % is calculated with COUNTIFS.

- Share % = issue tickets / 1500 x 100
- Cumulative % = running total of share, sorted largest first
- Repeat rate = tickets with repeat_contact "Yes" / issue tickets x 100
- Average rating = total of CSAT scores / rated tickets (out of 5)
- CSAT % = ratings of 4 or 5 / rated tickets x 100
- DSAT % = ratings of 1 to 3 / rated tickets x 100

|Issue|Tickets|Share %|Cumulative %|Repeat %|Avg hours|Avg rating|CSAT %|
|---|---|---|---|---|---|---|---|
|UPI payment failed, money debited|397|26.5|26.5|33.5|30.7|2.23|5.54|
|Refund delayed|296|19.7|46.2|37.8|48.1|2.00|1.35|
|Recharge or bill not updated|195|13.0|59.2|16.9|18.2|2.84|22.05|
|Cashback not received|167|11.1|70.3|10.2|24.2|2.77|19.16|
|KYC verification|159|10.6|80.9|27.0|35.3|2.45|11.32|
|Login or OTP issue|117|7.8|88.7|7.7|4.0|3.40|45.30|
|Account blocked|110|7.3|96.1|28.2|40.3|1.91|2.73|
|Wrong transfer|59|3.9|100.0|45.8|70.9|1.85|3.39|

![Pareto chart](pareto.png)

Highest repeat rate: **Wrong transfer** (45.8%).

Lowest CSAT: **Refund delayed** (1.35%), then **Account blocked** (2.73%) and **Wrong transfer** (3.39%). The highest, Login or OTP issue (45.30%), is still below 50%.

## 4. Monthly Ticket Volume Trend
**Steps:** Group the date column by month and count tickets.

MoM growth % = (this month - last month) / last month x 100

|Month|Tickets|MoM growth %|
|---|---|---|
|2026-09|503|-|
|2026-10|540|+7.4|
|2026-11|457|-15.4|

Tickets peaked in October and fell in November.

## 5. VOC themes
**Steps:** Read each unique comment, give it one theme, then count tickets by theme.

|Theme|Tickets|Share %|
|---|---|---|
|No clear status or reason|527|35.1|
|Refund / cashback delay|366|24.4|
|Money debited, not received|235|15.7|
|Hard to get help|197|13.1|
|Access problem|175|11.7|

## 6. CSAT by customer type
|Customer type|Tickets|Avg rating|
|---|---|---|
|Merchant|485|2.40|
|New|494|2.40|
|Regular|521|2.41|

CSAT is almost the same for all customer types (2.40 to 2.41), so there is no meaningful difference. Merchants are marginally lowest; their weakest issues: Wrong transfer (1.94), Account blocked (1.97), Refund delayed (2.02).

## 7-8. Bot and IVR
**Steps:** Filter channel to IVR and Chatbot. Transfer % = "Yes" / filtered tickets x 100.

|Issue|Transfer %|
|---|---|
|Account blocked|70.1|
|Wrong transfer|68.4|
|Refund delayed|60.7|
|Login or OTP issue|36.4|
|KYC verification|35.6|
|Recharge or bill not updated|33.3|
|UPI payment failed, money debited|29.5|
|Cashback not received|25.4|

Average rating: transferred 2.04, not transferred 2.50.

## 9. Root cause: UPI payment failed, money debited
These causes are **assumptions to test**, as the data does not show them.

1. Why do customers contact support? Money is debited but the payment shows failed.
2. Why are they worried? They do not know where the money is.
3. Why don't they know? No clear status or refund date is shown.
4. Why not? Bank or UPI status may reach the app late.
5. Why does that become a ticket? There may be no automatic update to the customer.

| Fishbone branch | Possible cause |
|---|---|
| Technology | Delayed bank response, timeouts |
| Process | No proactive update or refund timeline |
| People | Inconsistent agent answers |
| Policy | Long reversal window poorly explained |

## 10. Prioritization
Impact = tickets x (5 - average rating) / 100. Effort is my assumption (1 low, 3 high). Priority = impact / effort.

|Issue|Tickets|Avg rating|Impact|Effort|Priority|
|---|---|---|---|---|---|
|Refund delayed|296|2.00|8.9|2|4.4|
|UPI payment failed, money debited|397|2.23|11.0|3|3.7|
|Cashback not received|167|2.77|3.7|1|3.7|
|Recharge or bill not updated|195|2.84|4.2|2|2.1|
|KYC verification|159|2.45|4.1|2|2.0|

## 11. Customer journey
```mermaid
flowchart LR
A[Pays by UPI] --> B[Money debited] --> C[Status failed or pending]
C --> D[No clear update] --> E[Contacts support] --> F[Waits] --> G[Contacts again]
```
Pain points: unclear status, no refund date, repeat contact.

## 12. Bot / IVR flows
The current flow is assumed.
```mermaid
flowchart TD
A[Customer contacts bot] --> B[Selects payment issue] --> C[Generic reply] --> D{Solved?}
D -- No --> E[Agent asks details again]
```
Improved:
```mermaid
flowchart TD
A[Customer contacts bot] --> B[Bot fetches last transaction] --> C{Status}
C -- Success --> D[Share payment reference]
C -- Failed --> E[Show refund date and send updates]
C -- Pending --> F[Show next update time]
E --> G{Past refund date?}
G -- Yes --> H[Raise ticket and pass history to agent]
```

## 13. Metrics
Targets are proposals.

|Metric|Baseline|Target|
|---|---|---|
|Repeat rate, top issue|33.5%|25.1%|
|Average rating, top issue|2.23|2.73|
|CSAT %, top issue|5.54%|To be set|
|Bot/IVR transfer, all issues|41.5%|33.2%|
|Avg resolution hours, top issue|30.7|24.5|

## 14. BCP if bot or IVR is down
- Show an outage banner and route contacts to chat agents.
- Put money-debited cases at the front of the queue.
- Give agents an SOP and reply templates, with trained backup staff.
- Name an owner, send updates and review the incident afterwards.

## Limitations
Data is synthetic, so findings only show the method. Root causes, effort scores and targets are assumptions.

## Tools
Google Sheets (pivot tables, COUNTIFS, AVERAGEIFS) and Excel.
