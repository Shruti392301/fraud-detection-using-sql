# 🚨 SQL Fraud Detection System
📌 Project Overview

This project builds a rule-based fraud detection system using SQL to identify suspicious user behavior in transaction data.

Instead of machine learning, it uses advanced SQL techniques to simulate real-world fraud detection used in banking and fintech systems.

🧠 Fraud Detection Patterns

The system detects the following fraud patterns:

-- Velocity Fraud → Too many transactions in a short time
Geographic Impossibility → Different cities within 60 minutes
Transaction Spike → Sudden 5x increase in activity
High Amount Fraud → Unusually large transactions
Failed Transaction Abuse → Repeated failed attempts
Round Number Fraud → Suspicious amounts like 9999, 19999
Unusual City Usage → Rare or first-time locations
Multiple Cards Usage → One user using many cards
Shared Card Fraud → One card used by multiple users
Night Transactions → Activity during 0–4 AM
Risky Merchant Transactions → Crypto, betting, gambling
Sudden Amount Jump → Amount increases 5x from previous

👉 A user may appear multiple times if flagged under multiple fraud categories.

🛠 Skills Demonstrated
SQL (Advanced Level)
Common Table Expressions (CTEs)
Window Functions (LAG)
Aggregations & Filtering
Time-based Analysis
Fraud Detection Logic
🚀 Use Cases
Banking fraud detection systems
Payment gateway monitoring
Risk analysis in fintech
Transaction anomaly detection
Account takeover detection
