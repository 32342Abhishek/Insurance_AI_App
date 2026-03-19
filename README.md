# AI-Powered Parametric Insurance for India's Gig Economy

## Executive Summary
- Problem: Delivery workers lose income when weather, pollution, or restrictions stop orders.
- Solution: A parametric insurance workflow that uses verified external triggers and auto-starts claims.
- Outcome: Faster, fairer, and more transparent payouts with fraud controls and auditability.

## In Simple Words
This project is about protecting gig delivery workers from sudden income loss.

If heavy rain, unsafe air, or city restrictions stop deliveries, workers lose money for that day. This platform watches real-world signals and automatically starts payout processing when conditions cross agreed thresholds.

The goal is simple: less paperwork, faster support, and fair compensation during disruption days.

## Quick Pitch (30 Seconds)
When city disruptions stop deliveries, gig workers should not lose their entire week's income. This platform monitors trusted event data (rainfall, AQI, restrictions), confirms predefined thresholds, and initiates payout workflows automatically. The product is designed around weekly micro-premiums, fast claim handling, and responsible AI checks for fraud and fairness.

## Why This Is Different
- Weekly micro-premium model aligned with gig worker cashflow.
- Parametric insurance design with measurable and auditable triggers.
- India-specific risk context combining weather, air quality, and local restrictions.
- AI-supported fraud controls to reduce false or abusive claims.

## At a Glance
- Target users: Delivery partners (Swiggy, Zomato, Zepto, Amazon, and similar)
- Core value: Automatic claim initiation based on verified external data
- Payment rhythm: Weekly premium model, matching gig income cycles
- Primary focus: Fast payout support for short disruption windows

## Persona-Based Scenario
### Persona
Ankit - Delivery Partner (Swiggy/Zomato)

- Age: 25
- Location: Bangalore
- Daily deliveries: 20-30
- Weekly income: INR 4500-INR 7000

### Problem
Heavy rainfall or extreme pollution prevents Ankit from working for 1-2 days, reducing his weekly income.

### Solution
The system monitors external conditions using APIs and triggers automated claim and payout workflows when thresholds are crossed.

## How It Works (Step by Step)
1. Worker signs up and shares basic work profile.
2. Platform estimates weekly risk based on city and disruption history.
3. Worker pays a small weekly premium.
4. System continuously tracks weather, AQI, and restriction feeds.
5. If trigger conditions are met, claim flow starts automatically.
6. Fraud checks run in the background to protect honest users.
7. Eligible payout is processed with minimal manual effort.

## Weekly Premium Model
Gig workers are paid weekly, so pricing follows the same cycle.

Premium inputs:
- Location risk score
- Weather disruption probability
- Historical disruption frequency
- Average weekly earnings

Example pricing:

| Weekly income range | Weekly premium |
| --- | --- |
| INR 3000-INR 5000 | INR 40 |
| INR 5000-INR 8000 | INR 70 |
| INR 8000+ | INR 100 |

This is an example baseline and can be tuned using pilot data.

## Parametric Triggers
Payout workflows are triggered by measurable external parameters.

| Trigger type | Condition |
| --- | --- |
| Heavy rainfall | Rainfall > 50 mm for >= 3 hours |
| Extreme heat | Temperature > 45 C |
| Severe pollution | AQI > 400 |
| Curfew or zone shutdown | Government restriction feed indicates closure |

These objective triggers reduce claim disputes and make decisions faster.

## AI/ML Integration
### Risk Assessment
Models estimate disruption probability using geospatial and historical event data.

Candidate models:
- Random Forest
- Gradient Boosting
- Logistic Regression

### Fraud Detection
AI flags suspicious claim behavior, including:
- Fake location evidence
- Repeated claims with inconsistent context
- Unusual activity drop compared to baseline delivery pattern

Techniques:
- Anomaly detection
- Behavioral pattern analysis

## Payout Logic (Easy Example)
A simple payout estimate can be:

$$
payout = \min(weekly\_cover,\ missed\_hours \times avg\_hourly\_income)
$$

Where:
- `weekly_cover` is the policy cap for the week.
- `missed_hours` is estimated from disruption windows.
- `avg_hourly_income` is derived from recent verified earning history.

This keeps payouts predictable and transparent for workers.

## Sample User Journey (With Numbers)
1. Ankit enrolls with weekly income in the INR 5000-INR 8000 band.
2. He pays a weekly premium of INR 70.
3. On Wednesday, rainfall crosses 50 mm for more than 3 hours in his service zone.
4. The trigger engine flags a disruption window of 6 missed working hours.
5. If his estimated average hourly income is INR 85:

$$
estimated\ payout = \min(weekly\_cover,\ 6 \times 85) = \min(weekly\_cover,\ INR\ 510)
$$

6. Fraud checks pass and payout processing is initiated automatically.

This example shows how workers get quick and understandable support during disruption days.

## Integration APIs
- Weather: OpenWeather API
- Air quality: AQI APIs
- Traffic/mobility: Google Maps APIs
- Platform integration: Mock APIs for delivery apps
- Payments: Razorpay or Stripe sandbox

## Technology Stack
- Frontend: React.js
- Backend: Python FastAPI
- Database: PostgreSQL
- AI/ML: scikit-learn, pandas, NumPy
- Cloud/deployment targets: AWS, Render, Vercel

## Analytics Dashboard
The platform dashboard tracks:
- Active policies
- Weekly premiums collected
- Disruptions detected
- Claims triggered
- Fraud alerts
- Average payout turnaround time

## Success Metrics (Target)
- Claim processing time: 90 percent of eligible auto-claims initiated within 10 minutes of trigger confirmation.
- False trigger rate: below 3 percent after confidence scoring and data cross-validation.
- Fraud model precision: at least 85 percent precision on flagged suspicious claims.

## Efficiency Improvements Planned
- Smarter trigger confidence scoring to reduce false positives
- Near real-time event ingestion for faster claims
- Better risk personalization by zone and worker pattern
- Automated fallback rules when external APIs are temporarily down

## Pilot Plan (Execution Ready)
- Pilot city: Bangalore
- Pilot size: 1000 delivery partners
- Pilot duration: 12 weeks
- Phase split:
	- Weeks 1-2: onboarding, baseline data validation, trigger dry runs
	- Weeks 3-10: live monitoring and payout automation with supervised review
	- Weeks 11-12: performance audit, pricing refinement, and scale-up decision
- Pilot outcomes to evaluate:
	- Time-to-payout improvement vs manual claims baseline
	- Worker satisfaction and retention signal
	- Trigger reliability and fraud detection quality

## Local Setup (Planned)
This repository currently contains documentation only.

Planned project layout:
```
frontend/
backend/
ml-models/
docs/
```

Planned run commands:
```bash
# Backend
cd backend
uvicorn app.main:app --reload

# Frontend
cd frontend
npm install
npm run dev
```

## Current Status
- Concept and architecture documented
- Trigger definitions drafted
- Pricing baseline defined
- Implementation scaffold pending

## Limitations and Safeguards
- Basis risk: real loss may differ from trigger-based payout.
- Data dependency risk: external API outages require fallback rules.
- Fraud edge cases: low-confidence claims can be routed to manual review.

## Compliance and Regulatory Path (India)
This project is designed as an insurtech workflow layer that should operate with a licensed insurance partner.

Working assumptions for pilot and production planning:
- Policy issuance, underwriting approval, and final claim settlement are executed under a licensed insurer framework.
- Product filing, policy wording, customer disclosures, and grievance mechanisms are aligned with applicable IRDAI requirements through the insurer partner.
- KYC, consent capture, data retention, and audit logging are implemented for every policy and claim event.
- Trigger definitions and payout rules are disclosed up front in plain language to reduce ambiguity.

## Claim Governance Model
- Step 1: Trigger validation engine checks event data quality and threshold breach confidence.
- Step 2: Eligibility engine verifies active policy, location coverage, and disruption window overlap.
- Step 3: Fraud and anomaly checks assign a risk flag (low, medium, high).
- Step 4: Decision routing:
	- Low risk: auto-process payout.
	- Medium risk: auto-process with post-audit sampling.
	- High risk: move to manual review queue.
- Step 5: Full audit trail is stored for model review, dispute handling, and compliance reporting.

## Unit Economics Snapshot (Illustrative)
Example weekly pool for 1000 workers:
- 500 workers in INR 40 tier
- 350 workers in INR 70 tier
- 150 workers in INR 100 tier

Estimated weekly premium pool:

$$
(500 \times 40) + (350 \times 70) + (150 \times 100) = INR\ 59,500
$$

Illustrative payout planning envelope:
- Target expected payout ratio: 55 to 65 percent of premium pool
- Expected weekly payout range: INR 32,725 to INR 38,675
- Remaining margin covers operations, fraud leakage buffer, and insurer risk load

This snapshot is for planning and should be recalibrated using real pilot loss experience.

## Fallback Policy for Data Outages and Trigger Conflicts
- Data outage mode: if primary event API fails, switch to secondary source and mark confidence as degraded.
- Grace window: hold automated decisions for up to 60 minutes while retrying failed data pulls.
- Escalation rule: if outage extends beyond grace window, route affected claims to provisional review queue.
- Trigger conflict rule: when sources disagree, apply majority-source logic plus conservative threshold buffer.
- Final override: unresolved conflicts are manually adjudicated with reason codes recorded in audit logs.

## Fairness Guardrails
- No direct use of protected attributes in pricing or claim decisions.
- Location-based risk features are monitored to prevent unfair concentration of high premiums.
- Income-band calibration is reviewed periodically so lower-income workers are not disproportionately penalized.
- Model performance is tracked by city zone and income band for precision, false positives, and payout delays.
- Quarterly fairness review updates trigger thresholds or model weights when adverse disparity is detected.

## FAQ
### Is this replacing regular insurance?
No. This is designed for short-term disruption coverage where objective trigger conditions are met.

### Why use parametric triggers?
Because they are measurable and fast to verify, which helps reduce delays.

### Can this work in multiple cities?
Yes. Trigger and pricing parameters can be configured city-wise.

## Future Improvements
- Mobile app for workers and claims visibility
- Near real-time event ingestion pipeline
- Direct integrations with delivery platforms
- Continuous model retraining with drift monitoring

## Demo Video
Coming soon.
