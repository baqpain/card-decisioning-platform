# Card Decisioning Platform

A multi-module decisioning system for credit risk, churn/retention, and personalized
offer targeting -- modeled on practices used in consumer credit/payments (e.g., Amex,
Capital One), built on public datasets.

## Modules
1. Credit risk scoring (Home Credit Default Risk)
2. Churn/retention (BankChurners)
3. Personalized offers (synthetic, derived from modules 1-2)

## Structure
- /data -- raw + processed (gitignored)
- /notebooks -- EDA
- /src -- reusable pipeline code
- /app -- Streamlit app
- /docs -- PRD, technical writeup, trade-off memo
- /models -- saved model artifacts

## Status
In progress -- Phase 0 complete.
