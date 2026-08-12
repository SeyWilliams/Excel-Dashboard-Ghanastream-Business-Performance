# Excel-Dashboard-Ghanastream-Business-Performance
Comprehensive Dataset Analysis &amp; Operational Insights on Ghanastream
GhanaStream Subscription & Churn Analytics

Executive analytics case study | Microsoft Excel | SubscriptionRevenue | Churn | Regional Performance
<img width="1920" height="1080" alt="Screenshot (48)" src="https://github.com/user-attachments/assets/c1273c0e-b7d5-4c69-bd5e-306f6c4da06e" />

GhanaStream Subscription & Churn Analytics is an end-to-end businessintelligence project built in Microsoft Excel to evaluatesubscription revenue, recurring revenue, customer churn, regionalperformance, subscription tiers, and device usage across a two-yeardataset covering 2023--2024.

The project converts raw subscription records into a structuredanalytical model, KPI layer, interactive PivotTable dashboard, and a setof business recommendations designed to support revenue growth andcustomer retention.

📊 Dashboard Preview



The dashboard provides interactive filtering by:

Device: Desktop, Mobile, Smart TV

Region: Eastern, Northern, Southern, Western Ghana

Subscription Year: 2023, 2024

It combines revenue, churn, device mix, regional contribution, tierperformance, and monthly recurring revenue into a single executive view.

🎯 Project Objectives

The analysis was designed to answer five core business questions:

How much revenue is GhanaStream generating?

Which subscription tiers and regions contribute the most revenue?

Where is customer churn concentrated?

Which devices dominate content consumption?

What actions could improve retention and recurring revenue?

🧩 Dataset & Business Structure

The analysis uses subscription-level transaction data containing fieldsrelating to:

Area           Key Fields

Subscription   Subscription Date, Plan Type, Subscription TierRevenue        Subscription Fee, Discount, RevenueCustomer       Order ID, Churn FlagGeography      State, RegionDevice         Mobile, Desktop, Smart TV

Business rules applied

Monthly plans carry 0% discount.

Annual plans receive a 10% discount.

Revenue is calculated as:

Revenue = Subscription Fee − (Subscription Fee × Discount)

Ghana's regions were mapped into four analytical zones:

Northern Ghana

Southern Ghana

Eastern Ghana

Western Ghana

🔧 Analytical Workflow

1. Data Preparation

Converted the raw dataset into an Excel Table.

Standardized dates, text, and numerical fields.

Cleaned inconsistent regional classifications.

Created calculated revenue logic.

2. KPI & Business Calculations

Built an analytical layer for:

Total Revenue

Total Orders / Customer Base

Monthly Recurring Revenue (MRR)

Annual Recurring Revenue (ARR)

Average Revenue Per User (ARPU)

Churn Rate

Device Distribution

3. PivotTable Analysis

Created PivotTables and PivotCharts to analyze:

Revenue by subscription tier

Revenue by region

Churn by subscription tier

Device distribution

Monthly MRR trends

Yearly revenue performance

4. Interactive Dashboard

Added slicers for Device, Region, and Year, allowing decision-makersto explore the data dynamically.

📈 Executive KPI Snapshot

KPI                                                      Result

Total Cumulative Revenue                      GH₵10.98M2023 Revenue                                       GH₵5.58M2024 Revenue                                       GH₵5.41MPremium Revenue / User                         GH₵8,310Standard Revenue / User                            GH₵5,640Basic Revenue / User                               GH₵2,558Peak Monthly MRR                             GH₵624,700Overall Churn Rate                                49.4%Mobile Streaming Share                            40.0%Desktop Streaming Share                               34.0%Smart TV Share                                        26.0%Top Regional Revenue         GH₵4.69M --- Western Ghana

🔍 Key Business Insights

1. Churn is the biggest strategic risk

The overall churn rate is 49.4%, with 989 churned users comparedwith 1,013 retained active subscribers.

Churn is high across every subscription tier:

Tier         Retained   Churned   Churn Rate

Basic             351       310        46.9%Standard          345       341        49.7%Premium           317       338    51.6%

Insight: Premium customers generate the highest revenue per user butalso show the highest churn rate. Retention efforts therefore need toprotect high-value customers rather than focusing only on subscribervolume.

2. Premium has the strongest monetization

Revenue per user increases substantially as customers move up thesubscription tiers:

Premium: GH₵8,310

Standard: GH₵5,640

Basic: GH₵2,558

Premium revenue per user is approximately 3.25× Basic.

Business implication: Premium retention can have an outsized effecton revenue compared with simply acquiring more low-value subscribers.

3. Western Ghana is the leading revenue region

Regional revenue contribution is:

Region                         Revenue       Share

Western Ghana     GH₵4,694,600   42.7%Southern Ghana            GH₵2,586,400       23.5%Eastern Ghana             GH₵2,264,200       20.6%Northern Ghana            GH₵1,441,060       13.1%

Western and Southern Ghana together contribute more than 66% of totalrevenue.

Business implication: The strongest regions should be protectedwhile growth initiatives are targeted at lower-contribution markets.

4. Mobile is the dominant streaming platform

Device usage is split across:

Mobile --- 40.0%

Desktop --- 34.0%

Smart TV --- 26.0%

Business implication: Mobile should be treated as a primary growthand retention channel, particularly where data affordability affectscontinued subscription.

5. Revenue remained relatively stable year over year

The dashboard records:

2023: GH₵5.58M

2024: GH₵5.41M

This indicates that the business generated broadly similar annualrevenue across the two years despite changes in subscriber behavior.

Key concern: Stable revenue alongside very high churn suggests thatcustomer replacement/acquisition may be masking underlying retentionweakness.

💡 Strategic Recommendations

1. Strengthen payment-renewal recovery

Introduce automated renewal reminders and retry logic for failedrecurring payments.

Objective: Recover subscribers who churn because of payment failuresrather than genuine dissatisfaction.

2. Build a mobile-first retention offer

Develop affordable mobile-oriented packages and data partnerships withtelecom providers.

Objective: Reduce cancellation driven by the cost of mobile data andmake continued streaming easier for price-sensitive users.

3. Protect Premium subscribers

Create targeted retention campaigns for Premium users showingcancellation or inactivity signals.

Potential interventions include:

Loyalty incentives

Multi-screen benefits

Personalized offers

Early renewal incentives

Targeted customer-support outreach

Objective: Protect the highest-value customer segment.

4. Expand strategically in lower-performing regions

Use the Western and Southern regions as benchmarks while developingtargeted acquisition campaigns for Northern and Eastern Ghana.

Objective: Reduce geographic concentration and diversify revenuesources.

5. Invest in locally relevant content

Use Premium subscription margins to support exclusive Ghanaian contentand local originals.

Objective: Increase platform stickiness and create stronger reasonsfor customers to maintain subscriptions.

🗺️ Suggested Implementation Roadmap

Phase                   Focus                   Priority

Months 1--3         Payment recovery,       🔴 Highrenewal reminders,churn monitoring

Months 4--6         Mobile/data             🟠 Highpartnerships andaffordable packages

Months 7--9         Premium retention and   🟡 Mediumloyalty initiatives

🛠️ Tools & Skills Demonstrated

Microsoft Excel

Excel Tables

PivotTables

PivotCharts

Slicers

Advanced formulas

SUMIFS

COUNTIF

IF / OR logic

Data cleaning

Dashboard design

Data Analytics

KPI development

Revenue analysis

Churn analysis

Customer segmentation

Regional analysis

Trend analysis

Business storytelling

Actionable recommendations

📌 Project Outcome

This project demonstrates the ability to move from raw subscriptiondata → cleaned analytical model → KPI calculations → interactivedashboard → business recommendations.

The analysis highlights a clear strategic message:

GhanaStream has a strong monetization opportunity, particularlythrough Premium subscribers and its leading regions, but high churn isthe major threat to sustainable recurring revenue.

The dashboard makes it possible for stakeholders to investigate thesepatterns interactively rather than relying on static reports.

📂 Project Structure

GhanaStream-Subscription-Analytics/
│
├── README.md
│
└── assets/
    └── ghanastream-dashboard.png

👤 Author

Emmanuel Williams

Aspiring Data Analyst | Excel | Data Analytics | BusinessIntelligence

