# Hey, I'm Clement 👋

Third-year Honours Data Science student at Western University, originally from Vancouver.

I like building things that answer real questions with data. So far, that's meant grocery prices, housing costs, and almost 38 million Clash Royale battles.

Looking for **Summer 2027 internships** in data science, data engineering, and product analytics.

---

## Projects

### 🛒 [BudgetPlate](https://github.com/cclementho/budgetplate)
A grocery price comparison tool for Canadian students and budget shoppers without a car. Enter your postal code, budget, and household size, and it ranks nearby No Frills, FreshCo, Walmart, and Loblaws stores by unit price and walking distance, then builds a weekly basket with meal ideas.

- Deterministic Python pipeline scrapes weekly flyers and parses prices and weights with regex. Replacing the old LLM parser cut per-scrape API cost from ~$0.45 to $0
- Price-history warehouse with a star schema, idempotent loads, and 7 data-quality checks after every load
- Weekly refresh runs on GitHub Actions, backed by 263 pytest tests
- **Stack:** FastAPI, React, Tailwind, PostgreSQL (Supabase), Claude API, OpenStreetMap, deployed on Render and Vercel

[Live app](https://budgetplate-pearl.vercel.app)

### ⚔️ [Clash Royale Product Analytics](https://github.com/cclementho/clash-royale-product-analytics)
Do card levels decide matches before they start? I analyzed 37.8 million ladder battles on an 8 GB laptop to find out.

- Being one card level behind drops your win probability from 50% to 36.4%, and 24% of battles below 5,000 trophies have a gap like that
- Player fixed-effects models suggest that number is actually an underestimate
- Players re-queue after a loss about 72% of the time, but less often as win streaks grow
- Designed an A/B test that caps the card level gap in matchmaking
- **Stack:** Python, DuckDB, SQL, statsmodels, Parquet

### 🏠 [Canadian Housing Affordability](https://github.com/cclementho/canadian-housing-analysis)
Did new-home prices outrun incomes across 7 Canadian cities from 2010 to 2023? Built on Statistics Canada data.

- Ottawa prices grew 79% while incomes grew 33%, the widest gap of any city
- Edmonton went the other way, with prices up 10% and incomes up 40%
- **Stack:** Python, SQLite, SQL (CTEs, window functions), pandas, Plotly, Gemini API

### 🎵 [Spotify Popularity Prediction](https://github.com/cclementho/Spotify-Popularity-Prediction)
Predicts whether a track will be popular from its audio features, comparing logistic regression, decision tree, and random forest models.

### 📈 [Equity Research: HCA Healthcare](https://github.com/cclementho/Equity-Research-Analysis)
A long pitch on HCA Healthcare for the Dodge & Cox competition (Dec 2024), covering industry analysis, payer mix, and valuation.

---

## Tools I use

**Languages:** Python, R, SQL, Java, C
**Data:** pandas, NumPy, scikit-learn, statsmodels, DuckDB, Plotly
**Web and backend:** FastAPI, React, Tailwind, PostgreSQL, SQLite
**Other:** Git, GitHub Actions, Unix, HTML

---

## Outside of code

I'm a Residence Don at Western, and I'm currently working as a lifeguard and swim instructor.

---

## Reach me

[LinkedIn](https://www.linkedin.com/in/cclementho) · [Email](mailto:clementho2017@gmail.com)
