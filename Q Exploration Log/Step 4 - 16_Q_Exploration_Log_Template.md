# NovaTech Q Exploration Log

**Student Name:** Rania Triek <br>
**Date:** September 5, 2026

## Q Exploration Questions

For each question, record Q's answer and cross-check against your dashboard.

| # | Question Asked | Q's Answer (summarize) | Dashboard Visual Used to Cross-Check | Dashboard Shows | Match? | Notes |
|---|---------------|----------------------|--------------------------------------|-----------------|--------|-------|
| 1 | What is the total marketing spend? (baseline, before Topic) | $353,510,938.80 | Marketing Funnel — Total Marketing Spend KPI | $353,510,938.80 | Yes | — |
| 2 | What is the win rate for sales deals? (baseline, before Topic) | 63.7% | Sales Pipeline — Win Rate KPI | 63.75% | Yes | — |
| 3 | How many high risk accounts do we have? (baseline, before Topic) | 56 | Customer Health — High Risk Accounts KPI | 56 | Yes | — |
| 4 | What is the total marketing spend? (re-test, after Topic) | $353,510,938.80 + forecast & daily breakdown | Marketing Funnel — Total Marketing Spend KPI | $353,510,938.80 | Yes | Topic improved answer with richer detail |
| 5 | What is the win rate for sales deals? (re-test, after Topic) | Could not answer |Sales Pipeline — Win Rate KPI | 63.75% | No | Boolean field (Is_Won) needs explicit calculation instruction to compute a rate |
| 6 | How many high risk accounts do we have? (re-test, after Topic) | 1,495 (misinterpreted as "Priority = high") | Customer Health — High Risk Accounts KPI | 56 | No | Q confused "high" in the question with the priority column's "high" value instead of using Is_High_Risk |
| 7 | Which campaign channel has the highest response rate? | Listed 5 channel names, no rates | Marketing Funnel — Leads by Channel | N/A (chart doesn't show response rate directly) | No | Q didn't calculate the rate |
| 8 | What is the average deal value by product category? | NovaPulse: $1,949.64, NovaEdge: $920.47 | Sales Pipeline — Revenue by Product | Consistent trend | Yes | — |
| 9 | Which product area has the most support tickets? | Notifications: 45,246 | Customer Health — Product Area Issues | Notifications highest | Yes | — |
| 10 | What is the average resolution time for critical priority tickets? | 1.78 days | Customer Health — Resolution Time by Priority | Consistent | Yes | — |
| 11 | Show me accounts with high deal value and negative customer sentiment | 67 accounts, $20.2M total (sentiment filter only) | Customer Health — Risk Indicators table | Partial overlap | Partial | Ignored "high deal value" condition |

## Reflection (include in written summary)

- Where did Q agree with the dashboard? <br>
Q agreed with the dashboard on direct, single-metric queries: total marketing spend ($353,510,938.80), average deal value by product category (NovaPulse: $1,949.64, NovaEdge: $920.47), product area with the most support tickets (Notifications), and average resolution time for critical priority tickets (1.78 days). These questions map cleanly to simple SUM, AVERAGE, or COUNT operations on a single field, which Q handles reliably.

- Where did Q disagree or struggle? Why? <br>
Q struggled with two categories of questions. First, questions requiring a calculated rate rather than a raw aggregate — such as "win rate for sales deals" and "which campaign channel has the highest response rate" — because Is_Won and campaign_response are boolean/flag fields, and Q needs an explicit instruction (e.g., percentage of true values) to turn them into a rate rather than just listing or counting raw values. Second, Q struggled with ambiguous wording: asking for "high risk accounts" caused Q to misread "high" as the priority field's value "high" instead of using the Is_High_Risk flag, producing 1,495 instead of the correct 56. Finally, on the multi-condition cross-dataset question ("high deal value AND negative sentiment"), Q applied only the sentiment filter and ignored the deal-value threshold, returning a partial rather than fully filtered answer.

- When would you use Q vs. the dashboard to answer a business question? <br>
Q is best for quick, single-metric lookups during a conversation — e.g., checking a total or an average on the fly without opening the dashboard. The dashboard is more reliable for anything involving calculated rates, multiple filter conditions, or comparisons across dimensions, since those require precise, pre-built logic that Q does not always infer correctly from natural language. For recurring weekly reporting or decisions that depend on exact multi-condition figures, the dashboard remains the source of truth, with Q reserved for ad hoc exploratory questions.