# Baseline — Test Case 1: Pricing Strategy

## Problem

A B2B SaaS compliance monitoring tool charges a flat $500/month regardless of company size. Customers range from 10-person startups to 5,000-person enterprises. This pricing leaves significant value on the table with large customers and likely prices out smaller ones.

## Analysis

### Why Flat Pricing Doesn't Work Here

Flat pricing fails when customers derive vastly different value from the product. A 5,000-person enterprise gets far more value from compliance monitoring than a 10-person startup — more employees to monitor, more regulatory exposure, higher cost of non-compliance. Charging both the same price means:

- **Undercharging enterprises** — they'd pay much more for the risk reduction they receive
- **Overcharging startups** — $500/month is steep for a 10-person company that may only need basic compliance

### Recommended Pricing Model: Tiered Per-Seat with Feature Gates

#### Value Metric: Per Seat (Employee)

Per-seat pricing aligns cost with the value driver — more employees = more compliance risk = more value from the tool. It's also familiar to B2B buyers and easy to understand.

#### Three Tiers

| Tier | Target | Price | Seats | Key Features |
|------|--------|-------|-------|-------------|
| **Starter** | SMBs (10-50 employees) | $8/seat/month | Up to 100 | Core compliance dashboard, basic alerts, email notifications, standard templates |
| **Professional** | Mid-market (50-500 employees) | $15/seat/month | Up to 1,000 | Custom policies, multi-department views, API access, Slack/Teams integration, audit trail |
| **Enterprise** | Large orgs (500+) | $22/seat/month | Unlimited | SSO/SAML, dedicated CSM, custom integrations, real-time monitoring, SLA, compliance reporting for board |

#### Revenue Impact

| Segment | Old Revenue | New Revenue (est.) |
|---------|-------------|-------------------|
| 10-person startup | $500/mo | $80/mo (10 × $8) |
| 100-person company | $500/mo | $1,500/mo (100 × $15) |
| 1,000-person company | $500/mo | $15,000/mo (1,000 × $15) |
| 5,000-person enterprise | $500/mo | $110,000/mo (5,000 × $22) |

The revenue from larger customers increases dramatically while smaller customers get a lower entry point, expanding the addressable market.

### Additional Pricing Considerations

**Annual discount:** Offer 15-20% discount for annual commitment to improve cash flow predictability and reduce churn.

**Usage-based add-ons:** Consider metered pricing for specific high-value features like API calls, custom report generation, or additional compliance frameworks (HIPAA, SOC 2, GDPR modules).

**Freemium/trial:** Offer a 14-day free trial of Professional tier to reduce friction. Consider a free tier for up to 5 users to build pipeline.

### Migration Strategy

Don't surprise existing customers with price increases:

1. Grandfather existing customers at current rates for 12 months
2. Notify of new pricing with 90-day lead time
3. Offer early-adopter discount (10%) for switching to annual plan during transition
4. For customers whose price would increase significantly, offer a phased step-up over 6 months

### Competitive Positioning

Research competitor pricing to ensure tiers are competitive. Position the Professional tier as the "best value" — most customers should land there. The Starter tier exists to capture small companies that would otherwise not buy, and the Enterprise tier exists to capture the premium willingness-to-pay of large organizations.

## Summary

Switch from flat $500/month to three-tier per-seat pricing ($8/$15/$22 per seat/month). This better captures value from enterprise customers, opens the market to smaller companies, and aligns price with the natural value metric of compliance monitoring. Expected revenue impact: 5-10x increase from enterprise segment, 2-3x overall ARR growth within 12-18 months.
