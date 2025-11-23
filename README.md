# MCM SaaS Launch Project

**Project:** Launch MCM App as a commercial SaaS product for computer repair shops
**Timeline:** Discovery calls November 2025, Launch January 2026
**Target:** First 10 shops at $1,499 launch pricing

---

## Project Overview

This repository contains all planning, documentation, and materials for launching MCM (Managed Care Manager) as a commercial product.

**Business Model:**
- Self-hosted license: $1,499 (launch special) / $2,500 (regular)
- Annual maintenance: $500/year (optional)
- 6-week cohort training program
- Discord/Facebook community support

---

## Project Documents

### Business Planning
- `SAAS_BUSINESS_MODEL.md` - Complete business model analysis, pricing strategy, revenue projections

### Discovery Call Materials
- `DISCOVERY_CALL_OUTLINE.md` - Talking points and demo walkthrough for group discovery calls
- `DISCOVERY_CALL_FAQ.md` - Comprehensive FAQ for prospect questions
- FB Messenger invite template (see outline doc)

### Technical Planning
- `GITHUB_REPO_STRATEGY.md` - Strategy for creating public `mcm-app-saas` repo separate from production

### To Be Created
- [ ] Stripe Billing Setup Guide (in progress)
- [ ] Software License Agreement
- [ ] Terms of Service
- [ ] Support & Maintenance Policy
- [ ] Onboarding Setup Guide
- [ ] 6-Week Training Curriculum
- [ ] Marketing Materials (flyers, email templates, social posts)

---

## Timeline

### November 2025
- [x] Create business model documentation
- [x] Create discovery call materials
- [ ] Send discovery call invites (Nov 25)
- [ ] Host discovery calls (Nov 26 or Nov 29)
- [ ] Gauge interest and validate pricing
- [ ] Create Stripe products & payment links
- [ ] Draft legal documents (license, terms)

### December 2025
- [ ] Sign first 10 customers
- [ ] Create public `mcm-app-saas` repository
- [ ] Test deployment from new repo
- [ ] Create onboarding materials
- [ ] Set up Discord/Facebook community
- [ ] Schedule 6-week training calls (January start)

### January 2026
- [ ] Week 1: Technical setup & platform walkthrough
- [ ] Week 2: Configuration & customer import
- [ ] Week 3: Sales training
- [ ] Week 4: Support training
- [ ] Week 5: Marketing strategies
- [ ] Week 6: Q&A & optimization

### Post-Launch
- [ ] Collect feedback from first cohort
- [ ] Create case studies
- [ ] Plan second cohort (March/April 2026)
- [ ] Increase pricing to $2,500

---

## Key Decisions Made

**Pricing:**
- Launch special: $1,499 (first 10 shops)
- Regular price: $2,500
- Annual maintenance: $500/year
- Week 1 satisfaction guarantee (full refund if not satisfied)

**Training Format:**
- Group cohort calls (not 1-on-1)
- 6 weekly calls, all recorded
- Discord/Facebook community for unlimited support

**Technical Requirements:**
- SyncroMSP required (not optional)
- MyRepairApp or RepairDesk
- Railway hosting (~$5/mo)
- Resend email service (free tier)

**Target Market:**
- Computer repair shops (solopreneurs to 10 employees)
- Existing MyRepairApp/RepairDesk users
- Shops interested in recurring revenue

---

## Next Steps

**Immediate (This Week):**
1. Send discovery call invites to 8-10 interested shops
2. Host discovery call(s) - Nov 26 or Nov 29
3. Validate pricing and interest
4. Decide whether to proceed based on response

**If Validated (December):**
1. Create Stripe products & payment links
2. Draft legal agreements
3. Create public GitHub repo
4. Build onboarding materials
5. Sign first customers

**If Not Validated:**
- Reassess pricing
- Consider different business model
- Or keep MCM as competitive advantage (don't commercialize)

---

## Repository Structure

```
mcm-saas-launch/
├── README.md (this file)
├── SAAS_BUSINESS_MODEL.md
├── DISCOVERY_CALL_OUTLINE.md
├── DISCOVERY_CALL_FAQ.md
├── GITHUB_REPO_STRATEGY.md
├── legal/ (to be created)
│   ├── LICENSE_AGREEMENT.md
│   ├── TERMS_OF_SERVICE.md
│   └── SUPPORT_POLICY.md
├── onboarding/ (to be created)
│   ├── SETUP_GUIDE.md
│   ├── WEEK_BY_WEEK_CURRICULUM.md
│   └── CUSTOMER_CHECKLIST.md
└── marketing/ (to be created)
    ├── EMAIL_TEMPLATES.md
    ├── FLYER_TEMPLATES/
    └── SOCIAL_MEDIA_POSTS.md
```

---

## Notes

- This project is SEPARATE from the main `mcm-app` production codebase
- Production MCM for Geek2Go continues in original repo
- This repo is for launch planning, documentation, and customer-facing materials only
- Source code will live in separate public `mcm-app-saas` repo (to be created)

---

**Last Updated:** November 2025
**Status:** Discovery phase - validating interest
