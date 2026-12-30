# RastaClear

### Fog forecasting and send-or-hold decision support for Punjab's motorways

RastaClear is an end-to-end machine-learning and MLOps application that helps logistics dispatchers make nightly truck-dispatch decisions during Punjab's winter fog season. Each afternoon, it estimates the probability of dense fog for motorway sections for tonight and tomorrow night, then provides a **send or hold** recommendation based on the estimated cost of a motorway closure versus delaying a truck overnight.

The project combines public weather and air-quality data, validated data pipelines, calibrated machine-learning models, an automated model feedback loop, a FastAPI service, a dispatcher dashboard, and production deployment on AWS.

**Project status: Completed and deployed.** The application was deployed on AWS EC2 and made available through HTTPS at [rastaclear.duckdns.org](https://rastaclear.duckdns.org/).

---

## At a glance

- **Use case:** Nightly fog-risk forecasting and logistics decision support for Punjab motorway sections.
- **Data coverage:** Five airports — Lahore, Islamabad, Faisalabad, Multan and Sialkot — across October 2022 to November 2026.
- **Historical data:** 175,539 hourly observations and 7,520 labelled airport-nights.
- **Forecast horizons:** Tonight and tomorrow night.
- **Model:** Calibrated logistic regression using 21 features.
- **Deployment:** AWS EC2, FastAPI, Nginx and HTTPS.
- **MLOps:** Prefect, DVC, MLflow, automated monitoring, retraining and gated model promotion.
- **CI/CD:** GitHub Actions, GitHub OIDC, AWS Systems Manager (SSM), deployment health checks and rollback.

## Problem and decision logic

Dense winter fog can close motorways overnight. A truck caught in a closure incurs idle-time, fuel, penalty and cargo-spoilage costs. The project estimates the cost of a closure at approximately **PKR 60,000 per truck**, compared with approximately **PKR 17,000** to hold a truck for one night.

RastaClear converts the forecast probability into an operational recommendation. The decision threshold used in the project is **29%**: when the estimated probability of dense fog exceeds this threshold, holding the truck is the lower-cost decision under the project's cost assumptions.

The system prepares its advice by 3 PM. Features are restricted to information available by that decision time to avoid future-data leakage.

## Data sources and preparation

RastaClear uses three public data sources:

| Source | Data used | Role |
|---|---|---|
| METAR airport reports | Visibility, temperature, dew point, humidity, wind and weather codes | Hourly observations and fog labels |
| Open-Meteo | Forecast temperature, humidity, dew point, wind, cloud and visibility | Nightly weather forecast features |
| CAMS via Open-Meteo | Forecast PM2.5 | Air-quality / smog feature |

Five airports are mapped to the motorway sections they represent. A night is labelled as a dense-fog night when visibility falls to **200 metres or less between 8 PM and 9 AM**.

The ingestion and preparation workflow includes:

- Scheduled hourly collection of airport observations and daily collection of weather and PM2.5 forecasts.
- Schema and data-quality validation using Pandera.
- Checks for missing or stale data, invalid physical values, duplicate records and potentially stuck sensor readings.
- Feature generation using only data available by 3 PM.
- Dataset and pipeline versioning with DVC, with remote storage in Amazon S3.

Critical validation failures stop a pipeline run rather than allowing invalid inputs to reach the model.

## Machine-learning approach

The system trains separate models for tonight and tomorrow night. The selected model is **logistic regression** using 21 features grouped around:

- Recent visibility and fog history.
- Conditions observed by 3 PM.
- Forecast weather conditions for the night.
- Forecast PM2.5 concentration.
- Calendar seasonality and airport identity.

The preprocessing pipeline uses median imputation with missing-value indicators, feature scaling, one-hot encoding for the airport and isotonic probability calibration. Calibration is important because the dispatch decision uses the predicted probability directly.

The team compared baseline approaches, logistic regression and LightGBM. Model selection used cross-validation on the training winters; the held-out 2025–26 winter was evaluated separately.

### Reported evaluation

| Measure | Result |
|---|---:|
| Tonight's test CSI | 0.57 |
| Same-as-last-night baseline CSI | 0.45 |
| Fog-night hit rate | 86% |
| Estimated fog-related cost in replay | PKR 6.4m → PKR 3.4m |
| Estimated cost reduction | 46% |

The cost comparison is a historical replay based on the project's assumptions and test-winter data; it is not a guarantee of future savings. See [`reports/model_report.md`](reports/model_report.md) and [`reports/model_evaluation.md`](reports/model_evaluation.md) for the detailed evaluation and assumptions.

## End-to-end MLOps lifecycle

Prefect orchestrates the recurring workflows, while DVC and MLflow support reproducibility and model lifecycle management.

1. **Ingest:** Collect hourly METAR observations and daily weather / air-quality forecasts.
2. **Validate:** Run Pandera schemas and project-specific data-quality checks.
3. **Build features:** Generate the airport-night feature set using only information available by 3 PM.
4. **Predict:** Produce calibrated fog probabilities and send-or-hold advice for tonight and tomorrow.
5. **Score:** Compare the previous night's forecast with observed conditions.
6. **Monitor:** Track predictive skill, model age and input drift.
7. **Retrain when required:** Trigger retraining when predictive skill falls below the configured threshold or the model becomes too old during fog season.
8. **Validate and promote:** Evaluate a challenger against the current champion on held-out recent nights. Promote it only when it passes the model acceptance checks; otherwise retain the champion.
9. **Reload and retain rollback option:** The API reloads an approved champion without a service restart, while the previous model remains available for rollback.

Input drift is monitored using the Population Stability Index (PSI). Drift raises a warning for review; it does not automatically trigger retraining because a shift in input distributions does not necessarily mean model skill has deteriorated. Predictive performance is monitored using Brier Skill Score against climatology.

MLflow tracks experiments and model versions. The registry's `champion` alias identifies the approved model used by the API, while a newly trained candidate is evaluated as a `challenger`.

See [`docs/feedback_loop.md`](docs/feedback_loop.md) and [`docs/monitoring.md`](docs/monitoring.md) for implementation details.

## System architecture and deployment

The production application runs on an **AWS EC2 t3.small instance in the Mumbai region**. Nginx is the public HTTPS entry point and routes requests to the dashboard, FastAPI backend and authenticated Grafana interface. Prefect schedules the data and model workflows. Prometheus collects service metrics for Grafana.

### Main components

| Component | Technology | Responsibility |
|---|---|---|
| Cloud compute | AWS EC2, Ubuntu 24.04 | Hosts the application and supporting services |
| Object storage | Amazon S3 | DVC remote data/model artifacts and backups |
| Reverse proxy and TLS | Nginx, Let's Encrypt | HTTPS entry point and request routing |
| API | FastAPI | Serves forecasts and corridor recommendations |
| Workflow orchestration | Prefect | Schedules ingestion, forecasting, scoring and retraining |
| Experiment tracking / registry | MLflow | Tracks runs, artifacts, model versions and champion alias |
| Data versioning | DVC | Versions datasets and pipeline outputs |
| Monitoring | Prometheus, Grafana | Tracks application, data and model health |
| Process supervision | systemd | Starts services on boot and restarts failed services |
| Deployment | GitHub Actions, AWS OIDC, SSM | Performs secure automated deployment to EC2 |

### Deployment and security

The deployment workflow is triggered by changes to the designated deployment branch:

1. GitHub Actions runs code quality checks, tests, security scans and the model acceptance gate.
2. GitHub Actions obtains short-lived AWS credentials through OpenID Connect (OIDC), restricted to the trusted repository and deployment branch.
3. AWS Systems Manager (SSM) runs the deployment script on the EC2 instance; the workflow does not require SSH-based deployment or long-lived AWS keys stored in GitHub.
4. The script updates the application, restarts the affected services and checks application health.
5. If the health check fails, the deployment script restores the previous code version and the workflow reports failure.

The deployment is configured to preserve server-side data and retrained model artifacts. The instance uses an IAM role for AWS access. Public inbound access is restricted to HTTP/HTTPS, with internal service endpoints kept behind the server and Nginx access controls.

The presentation recorded a deployment completing in approximately **22 seconds**. Deployment time can vary with the changes and environment.

## CI, testing and security

The GitHub Actions workflows run automated checks on code changes. The project includes linting, pytest, a model acceptance gate and security-focused checks, including:

- Gitleaks for accidental secret exposure.
- Bandit for Python security issues.
- CodeQL code scanning.
- `pip-audit` for known vulnerable Python dependencies.
- Dependency review for proposed package changes.
- `zizmor` and pinned GitHub Actions to help secure workflow configuration.

The model gate checks whether a rebuilt candidate satisfies the project's acceptance criteria before it can proceed through the release workflow.

## Repository structure

```text
.
├── .github/workflows/   # CI, security and deployment workflows
├── backend/             # FastAPI application
├── dashboard/           # Dispatcher dashboard
├── data/                # Data registry and pipeline data locations
├── docs/                # Project and implementation documentation
├── feasibility/        # Initial feasibility work and reference results
├── ml/
│   ├── ingestion/        # METAR, weather and air-quality ingestion
│   ├── validation/       # Pandera schemas and data-quality checks
│   ├── features/         # Labels and feature generation
│   ├── models/           # Model training and preprocessing
│   ├── evaluation/       # Model evaluation and cost analysis
│   ├── advice/           # Motorway risk and send-or-hold recommendations
│   └── feedback/         # Scoring, monitoring, retraining and promotion
├── monitoring/           # Prometheus, Grafana and alert configuration
├── pipelines/            # Pipeline commands and Prefect flows
├── reports/              # Model reports and evaluation results
├── tests/                # Automated tests
├── dvc.yaml              # DVC pipeline definition
├── dvc.lock              # Reproducible pipeline state
├── params.yaml           # Pipeline and model parameters
└── requirements*.txt     # Python dependencies
```

## Running locally

The repository's development workflow uses Python 3.12 and the locked dependency file. Some datasets and artifacts are stored in a private S3-backed DVC remote and are not included in the public Git repository. Access requires authorization from the project maintainers.

```bash
# Create and activate a virtual environment
python3.12 -m venv .venv
# macOS/Linux
source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1

# Install the locked dependencies
python -m pip install -r requirements-lock.txt

# Run the test suite
python -m pytest -q

# Start the API locally
uvicorn backend.main:app --reload --port 8010
```

To retrieve DVC-managed data, configure an authorized AWS identity using your organization's approved credential process or AWS profile, then run:

```bash
dvc pull
dvc status
```

Do not commit AWS credentials, access keys, `.env` files, private DVC configuration or other secrets. The deployed EC2 instance uses its IAM role; GitHub deployment uses OIDC. Refer to [`docs/data_versioning.md`](docs/data_versioning.md) for the project's DVC workflow.

Optional local services and workflows are documented in [`docs/feedback_loop.md`](docs/feedback_loop.md) and [`docs/monitoring.md`](docs/monitoring.md). The dashboard and supporting services may require additional configuration beyond starting the API.

## Live application

- **Application:** [https://rastaclear.duckdns.org/](https://rastaclear.duckdns.org/)
- **FastAPI documentation:** `/api/docs`
- **Grafana:** `/grafana` (authenticated)

The live service depends on the availability of the project infrastructure and upstream public data providers.

## Team and contributions

RastaClear was developed by a team of five. The work covered data engineering, machine-learning development and evaluation, MLOps, backend/API development, dashboard development and cloud deployment.

**Hammas Amir Khan — Deployment and dashboard contribution**

- Contributed to Docker and AWS deployment work.
- Worked on deployment of the application to AWS EC2 and integration with AWS S3-backed storage.
- Contributed to the deployment workflow using GitHub Actions, OIDC and AWS Systems Manager.
- Collaborated on the dispatcher dashboard.

Other team members contributed across data ingestion and validation, model development and evaluation, MLOps workflows, and backend development. See the project history and team planning documentation for the broader division of work.

## Data sources

- [Iowa Environmental Mesonet (IEM)](https://mesonet.agron.iastate.edu/) — airport METAR reports.
- [Open-Meteo](https://open-meteo.com/) — weather forecasts and CAMS air-quality data access.
- [Copernicus Atmosphere Monitoring Service (CAMS)](https://atmosphere.copernicus.eu/) — atmospheric composition and air-quality forecasts.

Please retain attribution to the upstream data providers when reusing project outputs.

## Limitations and future improvements

RastaClear was developed as a project deployment and pilot decision-support system. Its historical evaluation does not guarantee operational savings or forecast performance in future seasons. Airport coverage and observation completeness vary, and the team identified airport-specific false alarms and limited fog examples as areas for further evaluation. High availability and real alert delivery were also identified as possible future improvements.

---

**Repository:** [github.com/HammasAmir/Rasta-Clear](https://github.com/HammasAmir/Rasta-Clear)
