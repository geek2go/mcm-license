# MCM App - Frequently Asked Questions

**Version:** 1.0
**Last Updated:** November 2025

---

## PRICING & PAYMENT

### What's included in the $1,499?
- MCM App platform license (self-hosted, yours forever)
- Complete technical setup and deployment
- 6 weekly group cohort training calls (live + recorded)
- Unlimited community support (Discord or Facebook group)
- Complete documentation (sales, support, marketing materials)
- Access to all platform features and integrations

### Is $1,499 really a special price?
**Yes.** Normal price will be $2,500. The $1,499 launch special is only for the first 10 shops that sign up for the January 2026 cohort. After that, price increases to $2,500.

### What payment methods do you accept?
Stripe invoice (credit card, debit card). You'll receive a secure payment link via email.

### Is this a monthly subscription or one-time payment?
**One-time payment of $1,499.** No monthly fees to me. You own the platform forever.

### What are the ongoing costs after the initial $1,499?
**Required monthly costs:**
- SyncroMSP: $139/mo (per technician)
- BitDefender GravityZone: $1.30/endpoint (e.g., 30 devices = $39/mo)
- Railway hosting: $5/mo (Hobby plan)
- Resend email: $0 (free tier, up to 3,000 emails/month)

**Total: ~$183-250/month** depending on device count

**Optional:**
- Annual maintenance plan: $500/year (software updates, ongoing support)

### What's the refund policy?
**No refunds after deployment begins.** Once I've set up your MCM App instance and provided access, the sale is final. You can review the license agreement before paying.

---

## TECHNICAL REQUIREMENTS

### Do I need coding or technical skills?
**No.** I handle the deployment and technical setup. You just need to:
- Create Railway and Resend accounts (I'll show you how)
- Copy/paste API keys when I tell you to
- Basic computer skills (if you can use MyRepairApp, you can do this)

### What tools/accounts do I need?
**Required:**
- MyRepairApp or RepairDesk account (you probably already have this)
- SyncroMSP account (required - MCM is built for Syncro)
- Railway account (hosting platform - free to create, $5/mo Hobby plan)
- Resend account (email service - free tier)

**Recommended:**
- Admin email address
- Credit card for Railway and Syncro subscriptions

### Can I use a different RMM instead of Syncro?
**No.** MCM App is specifically built on Syncro's API. It won't work with other RMMs like NinjaRMM, Atera, Datto, etc.

However, Syncro is the most cost-effective RMM for Managed Care programs (per-technician vs. per-device pricing).

### Why is Syncro required?
MCM integrates deeply with Syncro's API for:
- Creating customers in your RMM automatically
- Syncing device counts for accurate billing
- Getting RMM installer links (Windows/Mac)
- Importing existing customers from Syncro
- Bulk asset synchronization

This automation is what makes MCM powerful. Without Syncro, you'd be managing devices manually.

### How much does Syncro cost?
**$139/month per technician** (NOT per device)

- Solopreneur: $139/mo (1 license)
- 2 technicians: $278/mo
- 5 technicians: $695/mo

This is cheaper than per-device RMMs like NinjaRMM ($3-5/device):
- 50 devices on Ninja: $150-250/mo
- 50 devices on Syncro: $139/mo (same price whether you have 10 or 100 devices!)

### What about antivirus software?
Syncro integrates with **BitDefender GravityZone** at **$1.30 per endpoint/month**.

Examples:
- 20 devices: $26/mo
- 50 devices: $65/mo
- 100 devices: $130/mo

No separate AV subscription needed.

### Where is my data stored?
On **YOUR Railway account**, not mine. Your customer data is completely private and isolated. I never see your data.

### What if Railway goes down?
Railway has 99.9% uptime. If there's an outage, your MCM App will be temporarily unavailable, but your data is safe (backed up by Railway). You can also export your database at any time.

### Can I export my data if I want to stop using MCM?
**Yes.** You have full access to your SQLite database. You can export customer data, purchase history, email logs, etc. at any time.

---

## PLATFORM FEATURES

### Does MCM work with MyRepairApp or RepairDesk?
- **MyRepairApp:** ✅ Fully integrated now
- **RepairDesk:** Coming Q1 2026

Both will auto-detect Managed Care purchases from your POS.

### What if I use a different POS system?
You can still use MCM, but you'll need to add customers manually (no auto-detection). Most repair shops use MyRepairApp or RepairDesk, so we prioritized those integrations.

### Can MCM handle billing/payment processing?
**Not yet.** MCM tracks renewals and sends reminders, but you collect payments through your normal process (invoice via MyRepairApp, Stripe, check, etc.).

Future feature: Stripe integration for automated billing.

### Does MCM send renewal invoices automatically?
MCM sends **renewal reminder emails** (30-day and 7-day reminders). You still need to manually create and send invoices through your POS or accounting system.

### Can I customize the email templates?
**Yes.** Email templates are stored in the platform. You can edit subject lines, body text, and add your branding. I'll show you how during training.

### Can I white-label the platform?
**Basic white-labeling:** Yes - change logo, shop name, and colors.

**Advanced customization:** Custom features require additional development (charged hourly).

### How many customers can MCM handle?
Tested with 100+ customers without issues. The platform can scale to 500+ customers with current architecture.

### Can I use MCM for multiple shop locations?
**No.** License is for single location only. Each location needs its own license ($1,499 per location).

If you have multiple locations, contact me for multi-location pricing.

---

## TRAINING & SUPPORT

### Are the training calls 1-on-1 or group?
**Group cohort calls** with 8-10 other repair shop owners. Live calls, same day/time each week for 6 weeks.

### What if I can't attend a live call?
**All calls are recorded.** Watch at your own pace. You can also ask questions in the Discord/Facebook group if you miss the live discussion.

### What topics are covered in the 6-week training?
- **Week 1:** Technical setup & platform walkthrough
- **Week 2:** Configuration, import customers, test workflows
- **Week 3:** How to sell Managed Care (sales training)
- **Week 4:** How to support customers (operations training)
- **Week 5:** Marketing strategies & materials
- **Week 6:** Q&A, optimization, advanced features

### What's the Discord/Facebook group for?
**Unlimited community support** during and after the 6-week program:
- Ask questions between calls
- Troubleshoot issues
- Share wins and strategies
- Learn from other shop owners
- Get advice from me + the cohort

(We'll vote as a group on Discord vs. Facebook)

### Do I get support after the 6 weeks end?
**Community group stays open** - you'll have ongoing access to ask questions and connect with other shops.

**For software updates and direct support from me**, you can add the **$500/year maintenance plan** (optional).

### What's included in the $500/year maintenance plan?
- Software updates and new features
- Bug fixes and security patches
- Integration updates (when MyRepairApp/Syncro APIs change)
- Email support (48-72hr response time)
- Priority access to new features

### What if I don't buy the maintenance plan?
You keep using MCM App forever (you own it). You just won't get updates or direct support from me after the 6 weeks. Community group access continues.

### Can I add the maintenance plan later?
**Yes.** You can purchase it anytime (not just after 6 weeks). If you run into issues or want updates, just reach out.

---

## MANAGED CARE BUSINESS MODEL

### How do I price my Managed Care plans?
**Recommended starting point:**
- **Managed Care Lite:** $199/year (1 support session included)
- **Managed Care Plus:** $299/year (unlimited support)

You can adjust based on your market, but these prices have worked well for me since 2021.

### What's included in a Managed Care plan?
**Typical offerings:**
- Remote monitoring & management (via Syncro RMM)
- Preventative maintenance (monthly check-ins, updates, cleanups)
- Priority support (phone/email/remote)
- Software updates & security patches
- Antivirus protection (BitDefender)
- Unlimited remote assistance (Plus tier)

### How do I sell Managed Care to customers?
**Covered in Week 3 training**, but quick overview:
- **At checkout:** "Would you like ongoing protection for your device?"
- **Follow-up calls:** Call past repair customers, offer peace of mind
- **Email campaigns:** Market to your database
- **In-shop signage:** Promote at counter, waiting area

**Sales playbook included** with scripts, templates, objection handling.

### How do I actually support Managed Care customers?
**Covered in Week 4 training**, but quick overview:
1. **Onboarding:** Welcome email, deploy Syncro RMM installer
2. **Monitoring:** Syncro alerts you to issues (disk space, antivirus, etc.)
3. **Proactive maintenance:** Monthly remote check-ins, updates, cleanups
4. **Support requests:** Remote in via Syncro, fix issues quickly
5. **Renewals:** MCM sends reminders, you collect payment

**Support manual included** with workflows, best practices, retention strategies.

### How many Managed Care customers do I need to break even?
**Depends on your costs, but rough estimate:**

**Year 1 investment:** ~$4,200 ($1,499 MCM + $2,196 overhead + $500 maintenance)

**Break-even:**
- 15 Lite customers ($199) = $2,985
- 10 Plus customers ($299) = $2,990
- **Total: 25 customers = ~$6,000** (close to break-even)

**Realistic Year 1:** 40-50 customers = $8K-12K revenue (profit after costs)

### What if I already have Managed Care customers?
**Perfect!** You can import them from Syncro or add them manually. MCM will start tracking their renewals immediately.

---

## BUSINESS & LEGAL

### Who owns the MCM App code?
**I own the intellectual property**, but you have a perpetual license to use it for your single shop location.

### Can I resell MCM to other shops?
**No.** The license prohibits resale or redistribution. Each shop needs to purchase their own license directly from me.

### Can I modify the code?
**For your own use, yes.** You can customize it for your shop's needs. You cannot resell modified versions.

### What if you stop supporting MCM in the future?
You keep the platform and all code. Since it's self-hosted on your Railway account, it will continue working. You can maintain it yourself or hire a developer.

### Is there a contract or commitment period?
**No contract, no commitment.** You pay $1,499 once, attend the 6-week training, and use MCM forever. You can stop using it anytime (but why would you? 😊).

### What happens if I close my shop?
The license is non-transferable. If you close your shop, you can't transfer MCM to another owner. You can stop using it (no penalties or fees).

---

## GETTING STARTED

### When does the first cohort start?
**January 2026.** Sign up by mid-December to secure your spot and $1,499 pricing.

### How long does setup take?
**Technical setup:** 1-2 hours (mostly me deploying the platform)

**Your time:** ~30 minutes to create accounts, provide API keys

**Full launch:** By Week 6, you'll be live and selling Managed Care

### What if I'm not ready to launch in January?
If you miss the January cohort, you'll be added to a future cohort (likely March/April 2026) at the **$2,500 price** (launch special will have ended).

### Can I see a demo before I buy?
**Yes - that's the discovery call!** I'll share my screen and walk through the entire platform, answer all questions live.

### Do you offer a free trial?
**No.** MCM is self-hosted on your account, so a trial would require full deployment. The discovery call demo + 6-week training ensures you know exactly what you're getting.

### What if MCM doesn't work for my shop?
**No refunds after deployment**, so make sure you understand what you're buying. Attend the discovery call, ask all your questions, review the license agreement before paying.

That said, if you're a computer repair shop using MyRepairApp/RepairDesk and Syncro, MCM will work great for you.

---

## COMPARISONS

### How is MCM different from a spreadsheet?
**Spreadsheet:**
- Manual entry, manual tracking
- No automation (miss renewals, lose revenue)
- No integrations (re-entering data from POS and RMM)
- Can't scale past 20-30 customers

**MCM:**
- Auto-detect purchases from POS
- Auto-send renewal reminders
- Auto-sync device counts from RMM
- Scales to 100+ customers easily

### How is MCM different from a generic CRM?
**Generic CRM (like HubSpot, Zoho):**
- Not built for repair shops
- No POS integration
- No RMM integration
- Expensive ($50-200/month)
- Complex setup

**MCM:**
- Purpose-built for repair shop Managed Care
- MyRepairApp, RepairDesk, Syncro integrations
- $5/mo hosting (after $1,499 one-time)
- Simple, focused on one job

### Should I just hire a developer to build something custom?
**Custom development costs:**
- $10,000-$50,000+ for a platform like MCM
- 3-6 months development time
- Ongoing maintenance & bug fixes (expensive)

**MCM:**
- $1,499 (ready now)
- Proven system (running since 2021)
- Includes training on how to sell & support
- Community of other shops using same platform

---

## STILL HAVE QUESTIONS?

**Email me:** [Your email]

**Schedule a follow-up call:** [Calendar link]

**Join the discovery call:** [Meeting link]

---

**Last Updated:** November 2025
**Version:** 1.0
