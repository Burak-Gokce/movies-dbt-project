# The Movies | Movie Industry Analytics

**How much can we learn about a film’s box office revenue before it opens?**

Our team used production budget, runtime and genre to predict revenue. Linear regression achieved the highest test R² of the five models we compared, explaining **52.3% of the variation in log box office revenue**. Higher budgets were associated with higher revenue, but the relationship did not guarantee a profit.

This repository contains the **dbt transformations** for a team project based on *The Movies Dataset* (TMDB data distributed through Kaggle). The findings below summarize the wider project, including our Power BI report and Python analysis.

[Explore the dbt models](models/) · [Project configuration](dbt_project.yml)

## Four questions we investigated

| Question | What we found |
| --- | --- |
| How closely do budgets track revenue? | The correlation between **log budget and log revenue was about 0.73**. Mid-budget films showed a higher risk of losses in our sample. |
| Do audience ratings differ by genre? | Documentaries, war films and historical films had higher average ratings. Action and adventure films attracted more votes. Vote counts do not measure viewership directly. |
| How did the genre mix change from 1950 to 2016? | Documentary and horror gained share of film production, while westerns and crime films lost share. Production share measures what studios made, not what audiences watched. |
| Do longer films receive higher ratings? | Long films averaged **6.9** compared with **6.1** for short films. The same pattern appeared across 12 genres. |

## From source data to analysis

We used SQL and dbt in BigQuery to prepare movie data for reporting and modeling. This diagram summarizes the workflow at the layer level.

```mermaid
flowchart TD
    A[Movie data in BigQuery] --> B[Staging]
    B --> C[Intermediate models]
    C --> D[Data marts]
    D --> E[Power BI reports]
    D --> F[Python regression analysis]
```

| dbt layer | Role |
| --- | --- |
| [Staging](models/staging/) | Prepare source fields for consistent use across models. |
| [Intermediate](models/intermediate/) | Combine and transform staged records for reuse. |
| [Marts](models/marts/) | Organize results for analysis and reporting. |

## Predicting revenue before release

We compared five model configurations on the test set. The target was **log box office revenue**, so MAE and RMSE are in log units, not dollars.

| Model | Test R² ↑ | MAE ↓ | RMSE ↓ |
| --- | ---: | ---: | ---: |
| **Linear Regression** | **0.523** | 1.23 | **1.81** |
| Gradient Boosting | 0.499 | 1.23 | 1.85 |
| Tuned Gradient Boosting | 0.497 | 1.23 | 1.86 |
| XGBoost | 0.475 | 1.24 | 1.90 |
| Random Forest | 0.458 | 1.30 | 1.93 |

**Budget was the strongest predictor.** Holding runtime and genre constant, a 1% increase in budget was associated with approximately 0.83% higher predicted revenue. This estimate describes an association and does not establish a causal effect.

**Data quality matters.** The largest prediction errors clustered among 84 films with reported revenue below $10,000. A useful next step would be to verify those records and reassess performance before deciding whether to exclude any films.

## Running the dbt project

To inspect the SQL, start in [models](models/). Running the transformations requires dbt with the BigQuery adapter, a configured BigQuery profile matching [dbt_project.yml](dbt_project.yml), and access to the source tables referenced by the staging models.

From the repository root, check the connection before building the models and running configured tests.

```bash
dbt debug
dbt build
```

The dbt build covers the warehouse transformations. The Power BI report and Python experiments are separate parts of the project.

## Project team

Damla Eraslan · Gülay Yıldırım · Gökberk Ozan · Burak Gökçe
