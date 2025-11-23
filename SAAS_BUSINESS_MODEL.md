# MCM SaaS Business Model Analysis

**Document Created:** November 19, 2025
**Purpose:** Explore commercialization options for Managed Care Manager (MCM) platform

---

## Project Overview

**Managed Care Manager (MCM)** is a subscription management platform designed specifically for computer repair shops offering MSP-style managed care services to residential and small business customers.

### Origin Story
- **Launched:** 2021 as the sole backbone of Geek2Go's business model
- **Proven Track Record:** 4+ years of operation generating consistent recurring revenue
- **Business Evolution:** Remained core revenue stream even after expansion into mobile repair, console repair, and data recovery
- **Low Overhead:** Minimal operational costs with high profit margins

### Core Value Proposition
Enables repair shops to add **$20-30K+ in annual recurring revenue** with minimal overhead through automated subscription management.

---

## Platform Capabilities

### Current Features
✅ **Customer Lifecycle Management**
- Track subscriptions, renewal dates, and billing cycles
- Multiple plan types (Plus/Lite tiers)
- Status tracking (Active, Expired, Inactive, Cancelled, Archived)

✅ **Integrations**
- **MyRepairApp:** Auto-detect new purchases and renewals
- **Syncro RMM:** Sync customer profiles and device counts
- **Email Service:** Automated renewal reminders (30-day, 7-day)

✅ **Automation**
- Daily cron job for renewal reminders
- Auto-status updates (Expired → Inactive)
- Purchase history tracking
- Bulk operations (import from Syncro, sync all assets)

✅ **Dashboard & Reporting**
- Real-time metrics (MRR, ARR, active customers)
- Customer filtering and search
- Plan type analytics
- Revenue forecasting

### Potential Expansions
- **RepairDesk Integration** (frequently requested alternative to MyRepairApp)
- **Multi-user support** with role-based access
- **Advanced reporting** (churn rate, LTV, cohort analysis)
- **Payment processing integration** (Stripe, Square)
- **Customer portal** (self-service renewals, ticket submission)

---

## SaaS Business Model Options

### Option 1: Fully Managed SaaS

**Description:** Cloud-hosted, multi-tenant platform with ongoing support and updates

**Infrastructure:**
- Host all shops on shared infrastructure
- Dedicated databases per shop (data isolation)
- Automated backups and security updates
- 99.9% uptime SLA

**Pricing Tiers:**

| Tier | Monthly | Annual | Savings |
|------|---------|--------|---------|
| **Standard** | $129/mo | $1,299/yr | $249/yr (16%) |
| **Professional** | $199/mo | $1,999/yr | $389/yr (16%) |

**What's Included:**
- Complete hosting and infrastructure
- Automatic updates and new features
- Email/chat support (business hours)
- MyRepairApp + RepairDesk integrations
- Syncro RMM integration
- Email automation (renewal reminders)
- Up to 500 customers (Standard) / Unlimited (Professional)

**Cost Analysis (per shop/month):**
- Infrastructure: $5-10 (multi-tenant optimization)
- Email service: $3-5 (Resend API)
- Support overhead: $20-40 (amortized across customer base)
- **Total cost:** ~$30-55/shop
- **Margin:** $74-169/shop/month

**Revenue Projections:**

| Shops | Monthly (Standard) | Annual Revenue |
|-------|-------------------|----------------|
| 10 shops | $1,290 | $15,480 |
| 25 shops | $3,225 | $38,700 |
| 50 shops | $6,450 | $77,400 |
| 100 shops | $12,900 | $154,800 |

---

### Option 2: Self-Hosted License

**Description:** One-time purchase with optional annual maintenance, customer manages their own hosting

**Pricing:**
- **Initial License:** $2,500 one-time
- **Setup & Onboarding:** Included (up to 10 hours)
- **Annual Maintenance (optional):** $499/year
  - Includes updates, bug fixes, limited support (email only)
  - Without maintenance: No updates, no support after 90 days

**What's Included:**
- Complete source code access
- Deployment on customer's Railway account (or similar)
- Initial configuration and setup assistance
- 90 days of email support
- Documentation and setup guides

**Customer Responsibilities:**
- Monthly hosting costs (~$10-25/month on Railway)
- Database backups
- Security updates (if not on maintenance plan)
- Email service costs (~$5-10/month)

**Cost Analysis (per customer):**
- Initial setup time: ~8-12 hours @ $200/hr = $1,600-2,400 (your time)
- **Initial margin:** $100-900 per sale
- **Annual maintenance margin:** ~$450/year (minimal ongoing support)

**Revenue Projections:**

| Sales | One-Time Revenue | Annual Maintenance (50% uptake) |
|-------|------------------|--------------------------------|
| 10 shops | $25,000 | $2,495/yr |
| 25 shops | $62,500 | $6,238/yr |
| 50 shops | $125,000 | $12,475/yr |

---

### Option 3: Hybrid Model (Recommended)

**Description:** Offer both managed SaaS and self-hosted options to capture different market segments

**Tier Structure:**

#### **Tier 1: "Managed Cloud"**
- **$129/month** or **$1,299/year**
- Fully hosted, zero technical overhead
- Target: Shops with <5 staff, no IT person
- Best for: Quick start, minimal technical knowledge

#### **Tier 2: "Professional Cloud"**
- **$199/month** or **$1,999/year**
- Everything in Managed + priority support + advanced features
- Target: Growing shops, 5-15 staff
- Best for: Shops scaling managed care programs

#### **Tier 3: "Self-Hosted Enterprise"**
- **$2,500 one-time** + **$499/year maintenance**
- Full control, custom modifications allowed
- Target: Larger shops with IT staff, privacy concerns
- Best for: Shops wanting full ownership and customization

**Market Segmentation:**
- **70% will choose Managed Cloud** (easier, hands-off)
- **20% will choose Professional Cloud** (growing, need support)
- **10% will choose Self-Hosted** (control freaks, larger operations)

**Revenue Model (50 customers):**
- 35 x Standard Cloud @ $1,299/yr = $45,465
- 10 x Professional Cloud @ $1,999/yr = $19,990
- 5 x Self-Hosted @ $2,500 + $499 maintenance = $14,995
- **Total Annual Revenue:** $80,450

---

## ROI for Customers

### Value Calculation

If MCM helps a repair shop generate **$20,000-30,000/year** in managed care revenue:

| Pricing Tier | Annual Cost | % of Revenue Generated | ROI |
|--------------|-------------|------------------------|-----|
| Standard SaaS ($129/mo) | $1,548 | 5-7% | 1,192% - 1,838% |
| Annual SaaS ($1,299) | $1,299 | 4-6% | 1,440% - 2,210% |
| Self-Hosted ($2,500) | $2,500* | 8-12%* | 700% - 1,100%* |

*Self-hosted pays for itself in 1-2 months of new subscriptions, then effectively "free" (minus hosting)

### Payback Period
- **SaaS tiers:** ROI positive from month 1 (platform enables the revenue)
- **Self-hosted:** Pays for itself after 3-5 new managed care customers

**Bottom Line:** This is a no-brainer investment for shops looking to add recurring revenue.

---

## Cost Structure & Margins

### Managed SaaS Costs (per shop/month)

**Infrastructure (Multi-tenant):**
- Railway hosting: $5-10
- Database storage: $1-2
- Email service (Resend): $3-5
- CDN/bandwidth: $1-2
- **Subtotal:** $10-19/shop

**Support & Maintenance:**
- Customer support (amortized): $15-25
- Bug fixes & updates: $10-15
- Feature development: $5-10
- **Subtotal:** $30-50/shop

**Total Operating Cost:** $40-69/shop/month

**Margins:**
- Standard ($129/mo): **$60-89 profit** (47-69% margin)
- Professional ($199/mo): **$130-159 profit** (65-80% margin)

### Self-Hosted Costs (per customer)

**Initial Sale:**
- Setup time: 8-12 hours @ $200/hr = $1,600-2,400
- **Margin:** $100-900 per sale (4-36%)

**Annual Maintenance:**
- Support time: ~4-6 hours/year = $800-1,200 value
- **Margin:** ~$0-200 per renewal (0-40%)

---

## Market Opportunity

### Target Market
- **Computer repair shops** in US/Canada
- **12,000-15,000 independent shops** nationwide
- **Growing MSP trend** among repair shops (COVID accelerated remote support needs)

### Market Segments

**Primary Target:**
- Shops doing $200K-1M annual revenue
- 2-10 employees
- Using MyRepairApp or RepairDesk
- Already thinking about recurring revenue

**Secondary Target:**
- Newer shops (<2 years) building business model
- Shops with existing managed services but manual tracking
- Franchises/multi-location operations

### Competitive Landscape

**Direct Competitors:** None (niche is too specific)

**Indirect Competitors:**
- Generic CRMs (too broad, no RMM integration)
- MSP-focused tools (too complex, enterprise-focused)
- Spreadsheets (manual, error-prone)

**Unique Position:** Only platform purpose-built for repair shops offering MSP-style subscriptions to consumers/small businesses.

---

## Go-to-Market Strategy

### Phase 1: Validation (Months 1-3)
1. **Facebook post** to gauge interest (repair shop communities)
2. **Beta program:** 5-10 shops at 50% discount ($65/mo or $649/yr)
3. Collect feedback, identify must-have features
4. Build case studies with real revenue numbers

### Phase 2: Launch (Months 4-6)
1. **Public launch** with full pricing
2. **Content marketing:** Blog posts, YouTube tutorials on building managed care programs
3. **Partnership outreach:** MyRepairApp, RepairDesk (affiliate/integration partnerships)
4. **Webinar series:** "How to Add $25K/Year with Managed Care Subscriptions"

### Phase 3: Scale (Months 7-12)
1. **Paid advertising:** Facebook ads targeting repair shop groups
2. **Conference presence:** Attend repair industry events (CTIA, Repair Summit)
3. **Referral program:** Current customers refer new shops (1 month free)
4. **Feature expansion:** RepairDesk integration, payment processing, customer portal

---

## Development Roadmap

### Must-Have Before Launch
- [ ] Multi-tenant architecture (separate databases per shop)
- [ ] User onboarding flow (self-service signup)
- [ ] Billing integration (Stripe for SaaS subscriptions)
- [ ] RepairDesk integration (expand market)
- [ ] White-label options (custom branding per shop)

### Nice-to-Have (Post-Launch)
- [ ] Customer portal (self-service renewals)
- [ ] Mobile app (iOS/Android)
- [ ] Advanced analytics (churn, LTV, cohorts)
- [ ] API for custom integrations
- [ ] Zapier integration

### Long-Term Vision
- [ ] Marketplace for managed care add-ons (backup, security, remote access)
- [ ] Payment processing (handle renewals automatically)
- [ ] Multi-location support (franchises, chains)
- [ ] Partner network (MSP tools, software vendors)

---

## Risk Assessment

### Technical Risks
- **Multi-tenancy complexity:** Requires database isolation, security hardening
- **Integration maintenance:** MyRepairApp/RepairDesk API changes
- **Scalability:** Current architecture handles 50-100 shops, needs refactor for 500+

**Mitigation:** Start with proven single-tenant code, gradually refactor for scale

### Business Risks
- **Market adoption:** Repair shops may be slow to adopt new business models
- **Support burden:** SaaS requires ongoing customer support
- **Churn risk:** If customers don't see ROI quickly, they'll cancel

**Mitigation:** Beta program validates demand, strong onboarding reduces churn

### Financial Risks
- **Development costs:** Building multi-tenant platform requires upfront investment
- **Cash flow:** SaaS revenue builds slowly (months 1-12)
- **Customer acquisition cost:** May need paid advertising to scale

**Mitigation:** Self-hosted option generates quick cash, funds SaaS development

---

## Financial Projections (3-Year)

### Conservative Scenario (Hybrid Model)

**Year 1:**
- 20 SaaS customers ($129/mo avg) = $30,960
- 5 Self-hosted customers = $12,500 + $2,495 maintenance = $14,995
- **Total Revenue:** $45,955
- **Operating Costs:** ~$15,000 (infrastructure + support)
- **Net Profit:** ~$30,955

**Year 2:**
- 50 SaaS customers ($129/mo avg) = $77,400
- 10 Self-hosted customers = $25,000 + $4,990 maintenance = $29,990
- **Total Revenue:** $107,390
- **Operating Costs:** ~$35,000
- **Net Profit:** ~$72,390

**Year 3:**
- 100 SaaS customers ($149/mo avg with price increase) = $178,800
- 15 Self-hosted customers = $37,500 + $7,485 maintenance = $44,985
- **Total Revenue:** $223,785
- **Operating Costs:** ~$65,000
- **Net Profit:** ~$158,785

### Optimistic Scenario

**Year 3:**
- 250 SaaS customers ($149/mo avg) = $447,000
- 25 Self-hosted customers = $62,500 + $12,475 maintenance = $74,975
- **Total Revenue:** $521,975
- **Operating Costs:** ~$125,000
- **Net Profit:** ~$396,975

---

## Recommendations

### If You Want Passive Income (Recurring Revenue)
**Go with Managed SaaS model:**
- Focus on Tier 1 ($129/mo) and Tier 2 ($199/mo)
- Build multi-tenant architecture from day 1
- Invest heavily in onboarding and customer success
- Target: 50 customers in Year 1, 100+ in Year 2

### If You Want Quick Cash (One-Time Sales)
**Go with Self-Hosted model:**
- Sell current codebase with setup support
- Minimal ongoing commitment
- Target: 10-15 sales in Year 1 = $25K-37.5K
- Use revenue to fund other projects

### If You Want Best of Both Worlds (Recommended)
**Go with Hybrid model:**
- Offer SaaS for ease-of-use (70% of market)
- Offer Self-Hosted for control freaks (30% of market)
- Diversified revenue (MRR + one-time)
- Hedge against churn risk

---

## Next Steps

1. **Validate demand** with Facebook post (gauge interest)
2. **Choose business model** based on goals (passive vs. quick cash)
3. **Identify 5-10 beta customers** from responses
4. **Offer beta pricing** ($65/mo or $649/yr for SaaS, $1,500 for self-hosted)
5. **Collect feedback** and refine product
6. **Build case studies** with real revenue numbers
7. **Public launch** with full pricing

---

## Final Thoughts

**This is a proven business model** (4+ years at Geek2Go) solving a real pain point (managing MSP-style subscriptions in a repair shop environment).

**The market exists** (12K+ repair shops, growing MSP trend).

**The ROI is undeniable** (platform costs 5-7% of revenue it generates).

**The question is:** Do you want to build a SaaS business, or keep this as your competitive advantage?

If you commercialize it, you're helping the entire repair industry evolve while building a recurring revenue stream for yourself.

If you keep it private, you maintain a competitive edge in your local market.

**Both are valid strategies.** This document exists to help you make an informed decision.

---

**Document Version:** 1.0
**Last Updated:** November 19, 2025
**Author:** Claude Code + Laura (Geek2Go)
