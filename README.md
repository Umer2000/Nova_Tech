# 🚀 NovaTech Revenue Intelligence Dashboard

**A unified Amazon Quick (QuickSight) dashboard connecting marketing, sales, and support data — with a natural-language AI layer on top.**

Built as the capstone project for the **AWS AI & ML Scholars — Agentic AI Business Professional Nanodegree** (Udacity), this project turns three disconnected systems into one interactive view for **Sarah Chen, VP of Revenue Operations**, so leadership can see the full customer journey — and ask questions about it in plain English — without touching a spreadsheet.

**Author:** Rania Triek · **Date:** September 2026

---

## 📌 At a Glance

| | |
|---|---|
| **Role** | Business Intelligence Analyst |
| **Stakeholder** | Sarah Chen, VP of Revenue Operations |
| **Platform** | Amazon Quick (AWS QuickSight) |
| **Sources unified** | 3 datasets → 1 (499 deals · 2,240 leads · 3,000 tickets → 63,420-row joined dataset) |
| **Dashboard** | 3 interactive sheets, cross-sheet navigation, AI-powered Q&A |
| **Deliverable** | Executive report + full evidence trail (verification, transformations, Q testing) |

---

## 🗂️ Data Sources

```
                         ┌─────────────────────────────────────────┐
                         │          NOVATECH DATA SOURCES          │
                         └───────────────────┬─────────────────────┘
                                             │
        ┌────────────────────────────────────┬────────────────────────────────────┐
        ▼                                    ▼                                    ▼
┌──────────────────────┐          ┌──────────────────────┐             ┌────────────────────────┐
│      CRM Deals       │          │ Marketing Campaigns  │             │   Support Tickets      │
├──────────────────────┤          ├──────────────────────┤             ├────────────────────────┤
│ 499 deals, 20 cols   │          │ 2,240 leads, 20 cols │             │ 3,000 tickets, 20 cols │
│ + Days_to_close      │          │ + Campaign_ROI       │             │ + Resolution_Time_Days │
│ + Is_Won             │          │ + Is_Converted       │             │ + Is_High_Risk         │
└──────────┬───────────┘          └──────────┬───────────┘             └──────────┬─────────────┘
           │                                 │                                    │
           └─────────────────────────── account_id ───────────────────────────────┘
                                             │
                                             ▼
                            ┌───────────────────────────────────┐
                            │  NovaTech_Unified_Rania (SPICE)   │
                            │  63,420 rows — Left Join on CRM   │
                            └───────────────────────────────────┘
```

## 🏗️ Project Workflow

```
 STAGE 1                STAGE 2                 STAGE 3                 STAGE 4                STAGE 5
Verification    ──▶    Data Prep &     ──▶     3-Sheet          ──▶    AI Topic &     ──▶    Executive
 (Quick Chat           Unified Join            Dashboard               Quick Chat             Report &
 vs. data                                      (KPIs, filters,         (baseline →            Annotations
 dictionary,                                   cross-nav,              Topic →
 6+ entries)                                   cross-dataset           re-test,
                                                visual)                 11 questions)
```

## 📊 Dashboard Sheets

| Sheet | Focus | Key Visuals |
|---|---|---|
| **Marketing Funnel** | Campaign performance & lead conversion | Spend / Leads / Response KPIs, leads by channel, funnel stage distribution, ROI by campaign |
| **Sales Pipeline** | Deal flow & revenue | Deals / Win Rate / Revenue / Avg. Days-to-Close KPIs, loss reasons, revenue by product, win rate by region |
| **Customer Health** | Account risk & support load | Tickets / Resolution Time / High-Risk KPIs, ticket volume by account, product area issues, cross-dataset risk table (tickets + sentiment + deal value) |

Each sheet includes scoped filter controls and at least one cross-sheet navigation action linking support signals to the related sales context.

## 🤖 AI Layer: Quick Chat + Topic

A Topic (**"NovaTech Revenue Intelligence"**) was configured on the unified dataset with business-friendly synonyms and hidden internal ID fields, then benchmarked before/after and across 11 total questions:

| Result | Finding |
|---|---|
| ✅ Reliable | Direct, single-metric queries (totals, averages, counts on one field) |
| ❌ Struggled | Calculated rates from boolean fields (e.g. win rate, response rate) without an explicit instruction |
| ❌ Misread | Ambiguous wording overlapping a category value (e.g. "high risk" vs. `priority = "high"`) |
| ⚠️ Partial | Multi-condition cross-dataset questions (applied one filter, ignored the other) |

Full detail → [`Q Exploration Log/`](./Q%20Exploration%20Log)

## 💡 Key Insights

1. **Campaign ROI is negative across all six campaigns** (≈ -0.55 to -0.98), driven by a 27.2% lead response rate → reassess targeting before scaling spend.
2. **Win rate is 63.75%** across 496 deals, averaging 62 days to close → investigate loss reasons behind the ~36% lost deals.
3. **85 accounts are flagged high-risk** (negative sentiment + 3+ tickets in 30 days) → prioritize outreach, especially high-deal-value accounts, to reduce churn.

## 📑 Submission Checklist

| # | Deliverable | Description | Folder |
|---|---|---|---|
| 1 | Verification Log | 6 entries checking Quick Chat against the data dictionary, across all 3 knowledge bases | [`Verification log/`](./Verification%20log) |
| 2 | Data Transformation Evidence | Data type corrections, calculated fields, unified join diagram & config | [`Data transformation screenshots/`](./Data%20transformation%20screenshots) |
| 3 | Dashboard PDF Export | All 3 sheets, filters in action, navigation action | [`Dashboard PDF export/`](./Dashboard%20PDF%20export) |
| 4 | Before/After Topic Screenshots | Same 3 questions, pre- and post-Topic | [`Before after Topic screenshots/`](./Before%20after%20Topic%20screenshots) |
| 5 | Q Exploration Log | 11 questions across all 3 domains + 1 cross-dataset question | [`Q Exploration Log/`](./Q%20Exploration%20Log) |
| 6 | Executive Summary Text | Auto-generated from the published dashboard | [`Dashboard executive summary text/`](./Dashboard%20executive%20summary%20text) |
| 7 | Annotated Dashboard | 3+ quantified, action-oriented annotations | [`Annotated Dashboard Screenshots/`](./Annotated%20Dashboard%20Screenshots) |
| 8 | Executive Report | 1–3 page report for VP Sarah Chen | [`Written Report for VP/`](./Written%20Report%20for%20VP) |

## 🧭 How to Read This Submission

1. Start with **[`Written Report for VP/`](./Written%20Report%20for%20VP)** for the full narrative.
2. Check **[`Verification log/`](./Verification%20log)** and **[`Q Exploration Log/`](./Q%20Exploration%20Log)** for the underlying testing detail.
3. Browse **[`Dashboard PDF export/`](./Dashboard%20PDF%20export)** for the finished dashboard, filters, and navigation action.
4. See **[`Data transformation screenshots/`](./Data%20transformation%20screenshots)** and **[`Annotated Dashboard Screenshots/`](./Annotated%20Dashboard%20Screenshots)** for build evidence and in-dashboard insights.

## 8. File Index

### 📄 Verification Log
- [Verification log (markdown)](./Verification%20log/Step%201%20-%207a_verification_log_template.md)

### 🔧 Data Transformation Screenshots
- [novatech_crm_deals — data types](./Data%20transformation%20screenshots/novatech_crm_deals%20data%20type.png)
- [novatech_marketing_campaigns — data types](./Data%20transformation%20screenshots/novatech_marketing_campaigns%20data%20type.png)
- [novatech_support_tickets — data types](./Data%20transformation%20screenshots/novatech_support_tickets%20data%20type.png)
- [CRM calculated field](./Data%20transformation%20screenshots/crm%20calculated%20field.png) · [result](./Data%20transformation%20screenshots/crm%20calculated%20field%20result.png)
- [Days to close calculated field](./Data%20transformation%20screenshots/days_to_close%20calculated%20field.png) · [result](./Data%20transformation%20screenshots/days_to_close%20calculated%20field%20result.png)
- [Marketing calculated field](./Data%20transformation%20screenshots/marketing%20calculated%20field.png) · [result](./Data%20transformation%20screenshots/marketing%20calculated%20field%20result.png)
- [Support calculated field](./Data%20transformation%20screenshots/support%20calculated%20field.png) · [result](./Data%20transformation%20screenshots/support%20calculated%20field%20result.png)
- [NovaTech unified join diagram](./Data%20transformation%20screenshots/nova%20tech%20unified%20join%20diagram.png) · [join result](./Data%20transformation%20screenshots/nova%20tech%20unified%20join%20result.png)

### 📊 Dashboard PDF Export
- [Marketing Funnel Dashboard (PDF)](./Dashboard%20PDF%20export/Marketing_Funnel_Dashboard.pdf) · [with filters](./Dashboard%20PDF%20export/Marketing%20Funnel%20with%20filter.png)
- [Sales Pipeline Dashboard (PDF)](./Dashboard%20PDF%20export/Sales_Pipeline_Dashboard.pdf) · [with filters](./Dashboard%20PDF%20export/Sales%20Pipeline%20with%20filter.png)
- [Customer Health Dashboard (PDF)](./Dashboard%20PDF%20export/Customer_Health_Dashboard.pdf) · [with filters](./Dashboard%20PDF%20export/Customer%20Health%20with%20filter.png)
- [Navigation action](./Dashboard%20PDF%20export/Navigation%20action.png)

### 💬 Before/After Topic Screenshots
- Question 1: [before](./Before%20after%20Topic%20screenshots/Question%201%20before%20topic.png) · [after](./Before%20after%20Topic%20screenshots/Question%201%20after%20topic.png)
- Question 2: [before](./Before%20after%20Topic%20screenshots/Question%202%20before%20topic.png) · [after](./Before%20after%20Topic%20screenshots/Question%202%20after%20topic.png)
- Question 3: [before](./Before%20after%20Topic%20screenshots/Question%203%20before%20topic.png) · [after](./Before%20after%20Topic%20screenshots/Question%203%20after%20topic.png)

### 🔍 Q Exploration Log
- [Q Exploration Log (markdown)](./Q%20Exploration%20Log/Step%204%20-%2016_Q_Exploration_Log_Template.md)
- [Which campaign channel has the highest response rate?](./Q%20Exploration%20Log/Which%20campaign%20channel%20has%20the%20highest%20response%20rate.png)
- [What is the average deal value by product category?](./Q%20Exploration%20Log/What%20is%20the%20average%20deal%20value%20by%20product%20category.png)
- [Which product area has the most support tickets?](./Q%20Exploration%20Log/Which%20product%20area%20has%20the%20most%20support%20tickets.png)
- [What is the average resolution time for critical priority tickets?](./Q%20Exploration%20Log/What%20is%20the%20average%20resolution%20time%20for%20critical%20priority%20tickets.png)
- [Show me accounts with high deal value and negative customer sentiment](./Q%20Exploration%20Log/Show%20me%20accounts%20with%20high%20deal%20value%20and%20negative%20customer%20sentiment.png)

### 📝 Dashboard Executive Summary Text
- [Marketing Funnel — summary (docx)](./Dashboard%20executive%20summary%20text/Marketing%20Funnel.docx) · [screenshot](./Dashboard%20executive%20summary%20text/Marketing%20Executive%20Summary.png)
- [Sales Pipeline — summary (docx)](./Dashboard%20executive%20summary%20text/Sales%20Pipeline.docx) · [screenshot](./Dashboard%20executive%20summary%20text/Sales%20Pipeline%20Executive%20Summary.png)
- [Customer Health — summary (docx)](./Dashboard%20executive%20summary%20text/Customer%20Health.docx) · [screenshot](./Dashboard%20executive%20summary%20text/Customer%20Health%20Executive%20Summary.png)

### 🖊️ Annotated Dashboard Screenshots
- [Marketing Funnel — annotated](./Annotated%20Dashboard%20Screenshots/Marketing%20Funnel%20Dashboard.png)
- [Sales Pipeline — annotated](./Annotated%20Dashboard%20Screenshots/Sales%20Pipeline%20Dashboard.png)
- [Customer Health — annotated](./Annotated%20Dashboard%20Screenshots/Customer%20Health%20Dashboard.png)

### 📑 Written Report for VP
- [NovaTech Executive Report (docx)](./Written%20Report%20for%20VP/NovaTech_Executive_Report.docx)
