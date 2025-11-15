
```mermaid
flowchart TD

%% User Inputs
subgraph Users
    CUST[Customer]
    INT[Internal User]
    ADMIN[Admin]
end

%% Input Interfaces
CUST -->|Submit Feedback| WebUI[Web Interface / API]
INT -->|Submit Feedback + Objective Metrics| WebUI
ADMIN -->|Manage Metrics, Weights, Config| AdminUI[Admin Interface]

%% Application Layer
WebUI --> APIGW[API Gateway]
AdminUI --> APIGW

APIGW --> SRVC[Rating Service]
APIGW --> METRICSRV[Metric Management Service]
APIGW --> SCORECALC[Score Calculation Engine]

%% Services and DB
SRVC --> RDB[(Ratings Database)]
METRICSRV --> METRICDB[(Metrics & Weights DB)]
SCORECALC --> RDB
SCORECALC --> METRICDB
SCORECALC --> PERFDB[(Performance Score DB)]

%% Queries & Reports
APIGW --> REPORTSRV[Reporting / Query Engine]
REPORTSRV --> PERFDB
REPORTSRV --> RDB
REPORTSRV --> METRICDB

%% External Access
REPORTSRV -->|Query by vendor, type, time| ANALYTICS[Dashboard / Reports]
