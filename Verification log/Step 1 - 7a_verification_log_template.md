# NovaTech Data Verification Log

**Student Name:** Rania Triek <br>
**Date:** September 2, 2026

## Instructions

Query each pre-indexed knowledge base using Quick Chat. For each question, record the expected answer (from the data dictionary), Q's actual response, and whether they match. Minimum 6 entries (2 per data knowledge base).

## Verification Log

| # | Knowledge Base | Question Asked | Expected Answer | Q's Actual Answer | Match? | Notes |
|---|----------------|---------------|-----------------|-------------------|--------|-------|
| 1 | NovaTech CRM Deals | How many total deals are in the dataset? | 499 | 499 | Yes | Exact match with data dictionary |
| 2 | NovaTech CRM Deals | How many unique accounts are in the CRM data? | 85 | 85 | Yes | Exact match with data dictionary |
| 3 | NovaTech Marketing Campaigns | How many total marketing campaign records are in the dataset? | 2240 | 2240 | Yes | Exact match with data dictionary |
| 4 | NovaTech Marketing Campaigns | What is the date range of the marketing campaign data? | 2023-01-01 to 2025-01-31 | 2023-01-01 to 2025-01-31 | Yes | Exact match with data dictionary |
| 5 | NovaTech Support Tickets | How many total support ticket records are in the dataset? | 3000 | 3000 | Yes | Exact match with data dictionary |
| 6 | NovaTech Support Tickets | What is the date range of the support ticket data? | 2023-06-01 to 2025-02-28 | 2023-06-01 to 2025-02-28 | Yes | Exact match with data dictionary |
| 7 | NovaTech Reference Documents | Not attempted | — | — | N/A | Could not locate the Company Background knowledge base as a separate Quick Chat source in the workspace |

## Cross-Check

Pick one fact from above and confirm it independently in the QuickSight dataset preview.

- **Fact verified:** Number of unique accounts in CRM data
- **Chat said:** 85
- **QuickSight shows:** 85 (confirmed via Excel — account_id sequence ends at ACCT-085)
- **Consistent?** Yes
