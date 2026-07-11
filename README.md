# 🚨 SQL Fraud Detection System
## 📌 Project Overview

This project builds a rule-based fraud detection system using SQL to identify suspicious user behavior in transaction data.
Instead of machine learning, it uses advanced SQL techniques to simulate real-world fraud detection used in banking and fintech systems.

 ## Fraud Detection Patterns

The system detects the following fraud patterns:

1. Velocity Fraud → Too many transactions in a short time
2. Geographic Impossibility → Different cities within 60 minutes
3. Transaction Spike → Sudden 5x increase in activity
4. High Amount Fraud → Unusually large transactions
5. Failed Transaction Abuse → Repeated failed attempts
6. Round Number Fraud → Suspicious amounts like 9999, 19999
7. Unusual City Usage → Rare or first-time locations
8. Multiple Cards Usage → One user using many cards
9. Shared Card Fraud → One card used by multiple users
10. Night Transactions → Activity during 0–4 AM
11. Risky Merchant Transactions → Crypto, betting, gambling
12. Sudden Amount Jump → Amount increases 5x from previous

 A user may appear multiple times if flagged under multiple fraud categories.

 ## Skills Demonstrated

    SQL (Advanced Level)

    Common Table Expressions (CTEs)

    Window Functions (LAG)

    Aggregations & Filtering

    Time-based Analysis

    Fraud Detection Logic


 ## Use Cases
   * Banking fraud detection systems

   * Payment gateway monitoring
   
   * Risk analysis in fintech
  
   * Transaction anomaly detection
   
   * Account takeover detection
