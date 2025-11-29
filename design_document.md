# Ad Insight Analytics — Design Document

## 1. Introduction
Ad Insight Analytics is an internal reporting dashboard used by employees to monitor Google Ads performance. The tool uses the Google Ads API only for **read-only reporting** to support internal business intelligence.

## 2. Purpose
The tool allows internal staff to:
- Track campaign performance
- Analyze cost, clicks, conversions, CTR, ROAS
- View keyword performance
- Monitor search campaign effectiveness
It **does not** create, edit, or modify ads or campaigns.

## 3. Users
- Internal employees only
- No external customers
- No public access

## 4. System Architecture
1. User logs into internal dashboard
2. Backend server requests OAuth2 token (server-side)
3. Server calls Google Ads API (GoogleAdsService)
4. Retrieves metrics via GAQL
5. Stores data temporarily (in-memory or secure DB)
6. Displays results in dashboard UI

**Data Flow:**  
User → Dashboard Frontend → Backend API Server → Google Ads API → Backend → Dashboard UI

## 5. API Resources and Endpoints Used
Read-only fields from:
- campaign
- ad_group
- ad_group_criterion / keyword_view
- metrics: impressions, clicks, cost_micros, conversions, ctr, conversion_value, conversion_value_per_cost

## 6. Sample GAQL Queries

### Campaign performance (last 30 days)
```
SELECT
  campaign.id,
  campaign.name,
  metrics.impressions,
  metrics.clicks,
  metrics.cost_micros,
  metrics.conversions,
  metrics.ctr,
  metrics.conversion_value,
  metrics.conversion_value_per_cost
FROM campaign
WHERE segments.date DURING LAST_30_DAYS
```

### Keyword performance (last 30 days)
```
SELECT
  ad_group_criterion.keyword.text,
  metrics.clicks,
  metrics.impressions,
  metrics.ctr,
  metrics.conversions
FROM keyword_view
WHERE segments.date DURING LAST_30_DAYS
```

## 7. Authentication (OAuth2) Flow
- Use server-side OAuth2
- Obtain refresh token securely
- Store tokens encrypted on server
- All API calls are server-to-server (no client-side token exposure)

## 8. Features
- Dashboard Overview (summary metrics)
- Campaign Performance Table
- Keyword Performance Table
- Cost vs Conversions Graph
- CTR & ROAS Metrics Panel
- Search Campaign Breakdown

All features are read-only.

## 9. Security & Compliance
- No write/modification access to Google Ads
- OAuth tokens stored securely and encrypted
- Access limited to authorized employees
- No data sharing with third parties
- Regular audits and access controls

## 10. Deployment & Hosting
- Backend: any secure server (Node.js/Python) behind HTTPS
- Frontend: static site (GitHub Pages) or hosted SPA
- Database: optional, encrypted storage if storing reports

## 11. Appendix: Contact
Owner: Surendar  
Email: icsurendars@gmail.com
