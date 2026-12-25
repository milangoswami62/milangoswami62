### Milan Goswami

AI/ML engineer, graduating in 2028. I'm interested in machine learning systems that keep working when the data changes.

[LinkedIn](https://www.linkedin.com/in/milan-goswami-169769356/) · [FraudFlux live demo](https://milangoswami62.github.io/FraudFlux/)

---

#### Featured projects

**[FraudFlux](https://github.com/milangoswami62/FraudFlux)** — fraud detection that adapts when fraud patterns change · [Live demo](https://milangoswami62.github.io/FraudFlux/)  
Python · XGBoost · River · FastAPI · React · Pyodide

[![FraudFlux dashboard comparing an adaptive model with a frozen one](https://raw.githubusercontent.com/milangoswami62/FraudFlux/main/docs/media/demo.gif)](https://milangoswami62.github.io/FraudFlux/)

- **Learns online:** the models update as verified fraud labels arrive, and drift detectors watch for changes in fraud patterns.
- **Retrains carefully:** a new model replaces the current one only if it does better on held-out data.
- **Result:** after a sudden change in fraud patterns, PR-AUC is 0.434, against 0.093 for a model that never updates.
- **Limits:** payments and costs are simulated. When old fraud patterns return, it costs 7% more than the model that never updates.

**[PandemiQ](https://github.com/milangoswami62/PandemiQ)** — monthly dengue forecasts for Kerala's 14 districts · built with [Sunil Dhakad](https://github.com/sunildhakad01)  
Python · XGBoost · pandas · Streamlit

- **Forecasts next month:** trained on ten years of confirmed cases from the Kerala Health Department.
- **Tested fairly:** 336 forecasts over 24 months, each made using only earlier months.
- **Result:** 24% lower RMSE than assuming next month equals last month (56.9 cases against 74.5).
- **Limits:** the gain comes from 2024. In 2025 the simple baseline had slightly lower RMSE.

#### Web projects

- **[Netflix clone](https://github.com/milangoswami62/netflix-clone)** — a streaming home page with a video banner and previews that play on hover. HTML, CSS
- **[Uber clone](https://github.com/milangoswami62/uber-clone)** — a ride-booking landing page built with grid and flexbox. HTML, CSS

---

#### Tools in these projects

**Machine learning** — Python, XGBoost, River, online learning, drift detection, time-series forecasting, model evaluation  
**Backend & data** — pandas, Streamlit, FastAPI, PostgreSQL, Docker  
**Frontend** — HTML, CSS, React, TypeScript  
**Automation** — GitHub Actions, automated tests
