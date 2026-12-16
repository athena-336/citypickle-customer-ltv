# CityPickle: Customer Segmentation and 12-Month Lifetime Value

Capstone project for CityPickle, a New York City pickleball company (Columbia University, MS Applied Analytics). Team: Pride in the Kitchen (8 members).

CityPickle's CRM team needed to know **whom to contact, when, and with what message**. Customer value is very uneven: the top 5% of customers generate 42% of revenue and 62% of customers visit only once. We segmented pay-per-play customers by how they play, estimated each customer's lifetime value (LTV), and turned the scores into ready-to-use CRM lists.

## Headline results

| Result | Value |
|---|---|
| Bookings cleaned from HubSpot | 251,267 deals to 164,135 completed bookings, 37,552 customers |
| Booking-to-customer match rate | 99.51% |
| Customers scored (LIC and Times Square) | 21,434 |
| Customers prioritized for CRM action | 5,490, holding about $734K of predicted value |
| Segment quality | Silhouette 0.88 (LIC) and 0.89 (Times Square); stability ARI 0.99 |
| Simple 70% rule vs k-means | Same segment for 97% to 98% of customers |
| Top 20% by predicted LTV | Held 72% (LIC) and 77% (Times Square) of actual holdout revenue |
| Error per customer vs "same as last period" | $47 vs $86 (LIC, 12 months); $76 vs $126 (Times Square, 3 months) |

## Method

1. **Clean and join** HubSpot deals and contacts exports (email as customer key, completed bookings only, staff, coach and internal blocks removed).
2. **Segment** customers: corporate and event clients by rule (0.7 x event signal + 0.3 x work email >= 0.5), everyone else with k-means (k = 4) on booking mix. Segments: Social Players, Court Renters, Learners, Mixed Players.
3. **Model LTV per segment**: MBG/NBD for visits and drop-out, Gamma-Gamma for spend per visit. LTV = expected visits x expected spend per visit.
4. **Validate** with holdout tests against a pooled model and a "same as last period" baseline.
5. **Score and tier** every customer, then export a score file and four lists per venue: Active, At risk, Win-back, New.

Tools: Python, pandas, scikit-learn, lifetimes, Google Colab.

## Repository contents

| Path | What it is |
|---|---|
| `notebook/citypickle_scoring.ipynb` | Reusable scoring notebook: HubSpot export in, score file and CRM lists out |
| `docs/final_presentation.pdf` | Final client presentation |
| `docs/results_and_recommendations.pdf` | Written report |
| `docs/project_process_flow.pdf` | Step-by-step workflow from data to recommendations |
| `results/score_file_schema.csv` | Column names of the score file (no customer rows) |

## Data privacy

The HubSpot exports, customer score files and CRM lists contain customer names, email addresses and phone numbers belonging to the sponsor. They are **not** included in this repository.

## Running the notebook

1. Export the full deals and contacts history from HubSpot as CSV (see the export guide at the bottom of the notebook).
2. Save the files as `hubspot_deals.csv` and `hubspot_contacts.csv` next to the notebook.
3. Set the venue and export date in the Settings cell, then Run all.
