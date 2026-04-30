ProfitLens: Enterprise Contribution Margin Optimization Framework
🚀 Overview

ProfitLens is a strategic analytics framework designed to identify hidden margin leakage in a multi-channel retail business and simulate targeted interventions to improve profitability.

Unlike traditional dashboards, this project reconstructs profitability from first principles and translates data into CFO-level decision intelligence.

🎯 Business Problem

The business generated ₹3.27B in revenue, yet profitability remained constrained with a Contribution Margin (CM) of 10.1%.

Key question:

Where is margin being destroyed, and how can we improve profitability without increasing revenue?

🧠 Approach

A 32M-transaction profitability engine was built using a memory-efficient architecture to:

Reconstruct pricing and discount logic
Model cost-to-serve (COGS, fulfillment, marketing, payment)
Compute transaction-level contribution margin
Perform channel × category profitability analysis
Simulate operational and pricing interventions
🔍 Key Insights
1️⃣ Channel Misalignment
Online CM%: 14.1%
Offline CM%: -0.66%
Offline channel is structurally loss-making
2️⃣ Category-Level Margin Leakage
Offline Produce CM: -₹23.99M
CM%: -12.5%

A single category accounted for the majority of margin destruction.

3️⃣ Root Cause
High fulfillment cost (25 vs 15 online)
Discount structure misaligned with low-margin category
Cost-to-serve exceeding revenue capacity
⚙️ Strategic Simulation
Intervention 1 — Cost Optimization

Reduce fulfillment cost (25 → 18)

➡️ Impact: +₹17.6M

Intervention 2 — Pricing Optimization

Reduce discount (5% → 2%)

➡️ Impact: +₹5.9M

Combined Impact
Offline Produce CM improved from -₹23.99M → -₹0.42M
Enterprise CM increased from ₹331M → ₹355M

➡️ Net uplift: +₹23.6M (~7% improvement)

📊 Dashboard

A Power BI dashboard was developed to communicate insights:

Channel profitability comparison
Department margin ranking
Margin leakage diagnostics
Scenario impact visualization
🛠 Tech Stack
Python (Polars, NumPy)
Google Colab
Power BI
Large-scale data processing (32M+ rows)
📂 Project Structure
notebooks/ → Core analysis and modeling
data/ → Processed datasets for visualization
dashboard/ → Power BI dashboard
images/ → Dashboard snapshots
⚠️ Limitations
Pricing and cost structure are simulated
Channel assignment based on proxy logic
No behavioral elasticity modeling
No real-world operational constraints
🏁 Conclusion

This project demonstrates that:

Revenue growth can mask structural inefficiencies.

Through transaction-level profitability modeling and targeted intervention simulation, significant margin improvement can be achieved without increasing revenue.

💡 Key Takeaway

ProfitLens transforms data into actionable strategy by bridging:

Data → Insight → Decision → Quantified Business Impact

👤 Author

Niraj Karande
Data Analyst | Strategic Analytics Enthusiast
