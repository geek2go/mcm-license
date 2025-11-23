# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

---

## Project Overview

This repository contains **planning, documentation, and launch materials** for commercializing MCM (Managed Care Manager) as a SaaS product for computer repair shops. This is NOT the source code repository - it's a documentation and business planning project.

**Key Context:**
- MCM is a subscription management platform running at Geek2Go since 2021
- Proven business model: Managed Care subscriptions for residential/small business customers
- Launch goal: First 10 repair shops at $1,499 (launch special, normally $2,500)
- Timeline: Discovery calls November 2025, launch January 2026

**Separation of Concerns:**
- **This repo (`mcm-saas-launch`):** Business planning, legal docs, training materials, marketing
- **Production code (`mcm-app`):** Live Geek2Go instance with customer data (private, separate repo)
- **Customer code (`mcm-app-saas`):** Public repo for customer deployments (to be created)

---

## Repository Structure and Purpose

### Core Business Documents
- **`SAAS_BUSINESS_MODEL.md`** - Complete business analysis including:
  - Three pricing models (Managed SaaS, Self-Hosted, Hybrid)
  - Revenue projections (conservative and optimistic scenarios)
  - Market opportunity (12K-15K repair shops)
  - 3-year financial projections
  - Go-to-market strategy

- **`GITHUB_REPO_STRATEGY.md`** - Technical strategy for creating customer-facing public repository:
  - Two-repository strategy (private production vs. public customer deployments)
  - Security checklist (removing sensitive data before going public)
  - Railway deployment button setup
  - Version tagging strategy
  - Customer deployment workflow

### Discovery Call Materials
- **`DISCOVERY_CALL_OUTLINE.md`** - Conversational talking points for live group discovery calls (30-45 min):
  - Not formal slides, just organized discussion points
  - Includes live MCM App demo walkthrough
  - SyncroMSP tour (show remote access, asset management)
  - Pricing breakdown and ROI analysis
  - Q&A handling

- **`DISCOVERY_CALL_FAQ.md`** - Comprehensive FAQ covering:
  - Pricing & payment (Stripe, refund policy)
  - Technical requirements (SyncroMSP required, Railway hosting, Resend email)
  - Platform features and integrations
  - Training & support (6-week cohort, Discord/Facebook community)
  - Managed Care business model advice
  - Comparisons to alternatives

### Planned Folders (To Be Created)
- `legal/` - License agreement, terms of service, support policy
- `onboarding/` - Setup guides, week-by-week curriculum, customer checklists
- `marketing/` - Email templates, flyers, social media content

---

## Key Business Decisions

### Pricing Model (Finalized)
**Self-Hosted License:**
- Launch special: **$1,499** (first 10 shops)
- Regular price: **$2,500**
- Annual maintenance: **$500/year** (optional)
- **Week 1 satisfaction guarantee:** Full refund if not satisfied after Week 1

**What's Included:**
- MCM App platform license (self-hosted, perpetual)
- Complete technical setup and deployment
- 6 weekly group cohort training calls (live + recorded)
- Unlimited community support (Discord or Facebook group)
- Documentation (sales playbook, support manual, marketing materials)

### Training Format
- **Group cohort calls** (8-10 shops), NOT 1-on-1
- 6 weeks: Setup → Sales → Support → Marketing → Q&A
- All calls recorded for replay
- Discord/Facebook community for ongoing peer support

### Technical Requirements (Non-Negotiable)
- **SyncroMSP:** Required (MCM built on Syncro API) - $139/mo per tech
- **MyRepairApp or RepairDesk:** POS integration for auto-detecting purchases
- **Railway:** Hosting platform (~$5/mo Hobby plan)
- **Resend:** Email service (free tier, up to 3,000 emails/mo)
- **BitDefender GravityZone:** Antivirus via Syncro ($1.30/endpoint/mo)

**Why Syncro is required:**
- Per-technician pricing ($139 flat) vs. per-asset pricing ($3-5/device)
- Keeps overhead LOW as shops scale (50 devices = same cost as 5 devices)
- MCM integrates deeply (device counts, customer sync, installer links)

---

## Document Workflow and Editing Guidelines

### When Creating New Documents

**Legal Documents (Next Priority):**
- Software License Agreement - Define usage terms, refund policy (Week 1 guarantee), restrictions
- Terms of Service - Liability, warranty disclaimers, support scope
- Support & Maintenance Policy - What's included in $500/year maintenance vs. not

**Onboarding Materials:**
- Setup Guide - Step-by-step Railway deployment with screenshots
- Week-by-Week Curriculum - Detailed agenda for 6 training calls
- Customer Checklist - Pre-launch tasks (create accounts, gather API keys)

**Marketing Materials:**
- Email Templates - Discovery follow-up, payment reminders, onboarding welcome
- Flyer Templates - In-shop signage for customers to promote Managed Care
- Social Media Posts - Facebook/LinkedIn content for repair shop communities

### Writing Style Guidelines

**For Customer-Facing Docs (Discovery, FAQ, Onboarding):**
- Conversational, straightforward tone (not corporate/salesy)
- Assume reader is non-technical (repair shop owner, not developer)
- Use screenshots and step-by-step instructions
- Address common objections proactively
- Focus on "what you get" not "why you need this" (they already know Managed Care works from seeing real numbers)

**For Legal Docs:**
- Clear, plain language (avoid legalese where possible)
- Protect Laura while being fair to customers
- Clearly define refund policy (Week 1 guarantee)
- State restrictions (no resale, single-location use)

**For Technical Docs:**
- Step-by-step with numbered instructions
- Code examples use placeholders: `YOUR_API_KEY_HERE`
- Link to external resources (Railway docs, Syncro API docs)
- Include troubleshooting sections

---

## Project Timeline and Current Status

### Current Phase: **Discovery & Validation**
- Send discovery call invites via FB Messenger (Nov 25)
- Host discovery calls: Tuesday Nov 26, 4:30pm CST OR Friday Nov 29, 1pm CST
- Validate $1,499 pricing and gauge real interest
- **Decision point:** Proceed with launch or reassess based on response

### If Validated (December 2025):
1. Create Stripe products & payment links ($1,499 license, $500/year maintenance)
2. Draft legal agreements (license, terms, support policy)
3. Create public `mcm-app-saas` GitHub repo (clean, no sensitive data)
4. Build onboarding materials (setup guide, curriculum)
5. Sign first 10 customers
6. Set up Discord/Facebook community

### Launch Phase (January 2026):
- Week 1: Technical setup & platform walkthrough
- Week 2: Configuration & customer import
- Week 3: Sales training (how to sell Managed Care)
- Week 4: Support training (how to support customers)
- Week 5: Marketing strategies & materials
- Week 6: Q&A, optimization, advanced features

### Post-Launch:
- Collect feedback and create case studies
- Plan second cohort (March/April 2026)
- Increase pricing to $2,500 (launch special ends)

---

## Important Context for Future Work

### This is a Business Launch Project, Not a Code Project
**What this repo IS:**
- Business planning and strategy documents
- Customer-facing sales and training materials
- Legal agreements and policies
- Marketing templates and content

**What this repo is NOT:**
- The MCM App source code (that's in separate repos)
- A software development project
- Customer data or production configurations

### Relationship to Other Repositories

**Three separate repos:**
1. **`mcm-app`** (private) - Laura's production Geek2Go instance with real customer data
2. **`mcm-saas-launch`** (this repo) - Launch planning, docs, legal, training materials
3. **`mcm-app-saas`** (to be created, public) - Clean codebase for customer deployments

**When creating customer-facing materials:**
- Never reference Laura's specific customer data or API keys
- Use generic examples: "Your Shop Name", "customer@example.com"
- Refer to Geek2Go success story in aggregate (revenue numbers, 4+ years proven)
- Direct technical questions to future `mcm-app-saas` repo documentation

### Key Messaging Points

**When writing discovery/marketing content:**
- Emphasize: 4+ years proven at Geek2Go (backbone of business)
- Focus: This is the PLATFORM + TRAINING, not just software
- ROI: Platform pays for itself after ~10-15 customers
- Differentiation: Purpose-built for repair shops (not generic CRM)
- Support: Not just software - you get 6 weeks of training + community

**Common objections to address:**
- "Too expensive" → Compare to $10K+ custom development or 4 years trial/error
- "Why Syncro only?" → Per-tech pricing keeps costs low as you scale
- "Can I customize?" → Basic white-labeling yes, custom features = hourly rate
- "What if I fail?" → Week 1 guarantee removes risk

### Pricing Rationale (Reference for Consistency)

**$1,499 launch special:**
- 40% discount from regular $2,500 (creates urgency)
- Covers Laura's time: ~15-20 hours setup + 9 hours training calls = ~$60-80/hr effective rate
- Customers break even at ~10-15 Managed Care subscriptions (1-2 months)

**$500/year maintenance:**
- Covers ongoing updates when APIs change (MyRepairApp, Syncro)
- Email support (48-72hr response)
- New features as released
- Optional but recommended (most will purchase for peace of mind)

**Week 1 guarantee:**
- Full refund if not satisfied after Week 1 (within 7 days of purchase)
- Removes buyer risk while protecting Laura (haven't delivered all 6 weeks yet)
- After Week 1, all sales final (customer made informed decision)

---

## Version Control and Updates

**Git workflow:**
- Commit after completing major documents
- Use descriptive commit messages: "Add Software License Agreement with Week 1 refund policy"
- Tag major milestones: `v1.0-discovery-complete`, `v1.1-legal-docs-complete`

**Updating existing documents:**
- If business decisions change (pricing, guarantee terms), update ALL affected docs
- Key docs to check: README.md, SAAS_BUSINESS_MODEL.md, DISCOVERY_CALL_OUTLINE.md, FAQ
- Maintain consistency across all customer-facing materials

**When launch completes:**
- Update README.md timeline with actual dates
- Archive discovery call materials (keep for future cohorts)
- Create new docs: post-launch feedback, case studies, cohort 2 planning

---

## Notes

- **This is Laura's first time commercializing a software product** - balance professionalism with authenticity
- **Target audience is repair shop owners, not developers** - keep language accessible
- **Discovery calls are the critical validation step** - don't over-invest in materials until pricing/interest validated
- **Separate this project from production MCM** - customers should never see Geek2Go's private data or configurations
