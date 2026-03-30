# 🌐 Domain Intelligence Dashboard

A production-ready AWS-powered platform for real-time domain security, SEO, and traffic analytics.

## 🏗️ AWS Architecture

```
External APIs (WHOIS, SSL, SEO, Traffic)
        │
        ▼
  EventBridge (Scheduled)
        │
        ▼
  Lambda: domain_ingest ──► S3 Raw Bucket (encrypted)
        │                         │
        ▼                         ▼
  DynamoDB (domains)        S3 Processed Bucket
        │                         │
        ▼                         ▼
  Lambda: domain_query      Glue Catalog ──► Athena
        │                                       │
        ▼                                       ▼
  API Gateway (HTTP)                      QuickSight
        │
        ▼
  React Frontend
```

## 📁 Project Structure

```
Domain Intelligence Dashboard/
├── infrastructure/
│   ├── main.tf              # Terraform - S3, Lambda, DynamoDB, API GW, Athena
│   ├── variables.tf
│   ├── outputs.tf
│   └── athena_queries.sql   # Sample analytics queries
├── backend/
│   └── lambdas/
│       ├── domain_ingest/   # Data collection (WHOIS, SSL, SEO, Traffic)
│       ├── domain_score/    # Scoring engine
│       └── domain_query/    # API query handler
└── reactapp/                # React frontend
    └── src/
        ├── pages/           # Dashboard, Domain, Search, Compare
        ├── components/      # KpiCard, ScoreGauge, GeoHeatmap, RiskBadge
        └── services/        # API client with mock fallback
```

## 🚀 Quick Start (Local Development)

### Frontend (works immediately with mock data)
```bash
cd reactapp
npm install
npm start
# Opens at http://localhost:3000
```

### Backend (requires AWS credentials)
```bash
# Package each Lambda
cd backend/lambdas/domain_ingest && zip function.zip handler.py
cd backend/lambdas/domain_score  && zip function.zip handler.py
cd backend/lambdas/domain_query  && zip function.zip handler.py

# Deploy infrastructure
cd infrastructure
terraform init
terraform plan
terraform apply
```

## ☁️ AWS Services Used

| Service | Purpose | Cost Model |
|---------|---------|-----------|
| S3 | Raw + processed data storage | Per GB stored |
| Lambda | Data ingestion, scoring, query | Per invocation |
| API Gateway | HTTP API | Per request |
| DynamoDB | Domain records (on-demand) | Per RW unit |
| Athena | Analytics queries | Per TB scanned |
| Glue | Data catalog for Athena | Per crawler run |
| EventBridge | Scheduled daily refresh | Per rule |
| KMS | Encryption at rest | Per key/month |
| CloudWatch | Monitoring & alerts | Per metric |

## 🔐 Security Features

- KMS encryption for S3 and DynamoDB
- S3 public access blocked
- IAM least-privilege roles
- API Gateway CORS configured
- DynamoDB point-in-time recovery
- CloudWatch alarms for Lambda errors
- S3 versioning enabled

## 📊 Domain Scoring Model

```
Overall Score = SEO (35%) + Security (40%) + Traffic (25%)

SEO Score:
  - Domain Authority (50%)
  - Backlinks normalized (30%)
  - Organic keywords (20%)
  - Spam score penalty

Security Score:
  - SSL valid (+20), days remaining (+10)
  - DNSSEC (+5), SPF (+5), DMARC (+5), HSTS (+5)
  - Malware detected (-40)
  - Blacklisted (-30)
  - Phishing detected (-35)

Traffic Score:
  - Global rank (inverse normalized)
  - Bounce rate penalty

Risk Levels:
  - LOW:      score >= 75
  - MEDIUM:   score >= 50
  - HIGH:     score >= 25
  - CRITICAL: score < 25 or malware/blacklisted
```

## 🔌 External API Integration

Replace mock functions in `domain_ingest/handler.py`:

```python
# WHOIS - replace fetch_whois() with:
# https://www.whoisxmlapi.com/

# SEO - replace fetch_seo_mock() with Ahrefs:
# GET https://apiv2.ahrefs.com/?from=domain_rating&target={domain}

# Traffic - replace fetch_traffic_mock() with SimilarWeb:
# GET https://api.similarweb.com/v1/website/{domain}/total-traffic-and-engagement/visits

# Security - replace fetch_security_info() with VirusTotal:
# GET https://www.virustotal.com/api/v3/domains/{domain}
```

## 📈 Athena Analytics

Sample queries in `infrastructure/athena_queries.sql`:
- Top domains by score
- Risk distribution
- SSL expiry alerts
- Monthly trend analysis
- Country distribution
- Competitor comparison

## 🎨 Frontend Features

- **Dashboard**: KPI cards, risk pie chart, top domains bar chart
- **Domain Detail**: Score gauge, trend line chart, radar chart, geo heatmap, security checklist
- **Search**: Filter by risk level, add new domains
- **Compare**: Side-by-side comparison with bar + radar charts

## 🔧 Environment Variables

```bash
# React (.env)
REACT_APP_API_URL=https://your-api-id.execute-api.us-east-1.amazonaws.com/prod

# Lambda (set via Terraform)
RAW_BUCKET=domain-intel-raw-data-prod
PROCESSED_BUCKET=domain-intel-processed-data-prod
DYNAMODB_TABLE=domain-intel-domains-prod
```

## 💰 Cost Estimate (100 domains, daily refresh)

| Service | Monthly Cost |
|---------|-------------|
| Lambda (3000 invocations) | ~$0.01 |
| DynamoDB (on-demand) | ~$1-5 |
| S3 (10GB) | ~$0.23 |
| API Gateway (10K requests) | ~$0.035 |
| Athena (1TB scanned) | ~$5 |
| KMS | ~$1 |
| **Total** | **~$7-12/month** |
