# GitHub Repository Strategy for MCM App SaaS Launch

**Version:** 1.0
**Created:** November 2025
**Purpose:** Plan for creating separate public repository for customer deployments

---

## Current Situation

**Existing Repository:**
- **Location:** `mcm-app` (current private repo)
- **Purpose:** Your production Geek2Go MCM instance
- **Contains:**
  - Full source code
  - Your actual customer data (SQLite database)
  - Environment variables with YOUR API keys
  - Geek2Go-specific configurations
  - Git history with potentially sensitive commits

**Problem:**
- Can't share this repo publicly (contains your private data and keys)
- Customers need clean deployment without your data
- Need to track customer version separately from your production version

---

## Solution: Two-Repository Strategy

### Repository #1: `mcm-app` (PRIVATE - Your Production)
**Purpose:** Your live Geek2Go instance

**Keep this private and unchanged:**
- Continue running your business on this repo
- Your customer data stays here
- Your API keys and configurations
- Your custom modifications
- Deploy to your Railway account

**Do NOT:**
- Make this public
- Share access with customers
- Deploy customers from this repo

---

### Repository #2: `mcm-app-saas` (PUBLIC - Customer Deployments)
**Purpose:** Clean, deployable version for paying customers

**Create new public repository:**
- Fresh git history (no sensitive commits)
- No customer data or API keys
- Generic configuration templates
- Railway deployment button
- Customer-facing documentation
- Tagged releases for version control

**Customers will:**
- Fork or deploy directly from this repo
- Add their own API keys
- Deploy to their own Railway accounts
- Never see your production data

---

## Step-by-Step: Creating `mcm-app-saas`

### Step 1: Create New Repository

**On GitHub:**
1. Go to https://github.com/new
2. Repository name: `mcm-app-saas`
3. Description: "Managed Care Manager - Self-hosted subscription management for computer repair shops"
4. **Public** repository (so customers can deploy)
5. Do NOT initialize with README (we'll copy from mcm-app)
6. Create repository

### Step 2: Prepare Clean Codebase

**What to Include (copy from `mcm-app`):**
- ✅ All `/server` code (routes, services, middleware, cron)
- ✅ All `/client` code (React components, UI)
- ✅ `package.json` files (root, server, client)
- ✅ `schema.sql` (database structure)
- ✅ `.gitignore` (important!)
- ✅ Core documentation (README, setup guides)

**What to EXCLUDE:**
- ❌ `/server/db/mcm.db` (your actual database!)
- ❌ `.env` file (your API keys!)
- ❌ `/node_modules` (always excluded)
- ❌ `/client/dist` (build artifacts)
- ❌ Any Geek2Go-specific customizations
- ❌ Git history from mcm-app (start fresh)

### Step 3: Clean Sensitive Data

**Before copying, search for and remove:**

**1. Hardcoded API keys or tokens:**
```bash
# Search for potential secrets
grep -r "SYNCRO_API_KEY" .
grep -r "MYREPAIRAPP_API_KEY" .
grep -r "RESEND_API_KEY" .
grep -r "SESSION_SECRET" .
```

**2. Hardcoded URLs or domains:**
```bash
grep -r "geek2go" .
grep -r "mcm.geek2gomn.com" .
```

**3. Customer names, emails, or phone numbers in code/comments:**
```bash
grep -r "@" . # Look for email addresses
grep -r "555-" . # Look for phone numbers (examples)
```

**Replace with:**
- Environment variable references: `process.env.SYNCRO_API_KEY`
- Generic placeholders: `YOUR_SHOP_NAME`, `YOUR_DOMAIN`
- Example data: `customer@example.com`, `555-0100`

### Step 4: Create `.env.example` Template

**File:** `/server/.env.example`

```bash
# MCM App - Environment Variables Template
# Copy this file to .env and fill in your actual values

# Authentication
SESSION_SECRET=your_random_secret_key_here
ADMIN_USERNAME=admin
ADMIN_PASSWORD_HASH=run_generate-password-hash.js_to_create_this

# Syncro RMM Integration
SYNCRO_API_KEY=your_syncro_api_key_here
SYNCRO_BASE_URL=https://yourcompany.syncromsp.com
SYNCRO_POLICY_ID=your_policy_id_here

# MyRepairApp Integration
MYREPAIRAPP_API_KEY=your_myrepairapp_api_key_here

# Email Service (Resend)
RESEND_API_KEY=your_resend_api_key_here

# Database (Railway auto-provides)
DATABASE_PATH=/data/mcm.db

# Server (Railway auto-provides)
PORT=3000
NODE_ENV=production
```

**Include comments explaining where to find each key.**

### Step 5: Update README for Customers

**Create customer-facing README:**

**File:** `README.md` (new version for `mcm-app-saas`)

```markdown
# MCM App - Managed Care Manager

**Self-hosted subscription management platform for computer repair shops offering Managed Care services.**

## What is MCM App?

MCM (Managed Care Manager) helps you manage annual subscription plans for residential and small business customers, including:
- Customer lifecycle tracking
- Automated renewal reminders
- MyRepairApp/RepairDesk integration
- Syncro RMM integration
- Revenue metrics (MRR, ARR)
- Email automation

## Requirements

- Node.js 18+
- Railway account (hosting)
- SyncroMSP account (required)
- MyRepairApp or RepairDesk account
- Resend account (email service)

## Quick Deploy to Railway

[![Deploy on Railway](https://railway.app/button.svg)](https://railway.app/template/[YOUR_TEMPLATE_ID])

**One-click deployment** - Railway will:
1. Create your app instance
2. Set up PostgreSQL or SQLite database
3. Prompt you for environment variables
4. Deploy and start the app

**Then:**
1. Configure your environment variables (API keys)
2. Run database initialization
3. Create admin password
4. Login and start managing customers!

## Manual Installation

[Step-by-step manual setup instructions...]

## Documentation

- [Setup Guide](./docs/SETUP_GUIDE.md)
- [Environment Variables](./docs/ENVIRONMENT_VARIABLES.md)
- [API Reference](./docs/API_REFERENCE.md)
- [Troubleshooting](./docs/TROUBLESHOOTING.md)

## Support

- **Documentation:** Check `/docs` folder
- **Community:** [Discord/Facebook group link]
- **Email Support:** support@mcmapp.com (if you have maintenance plan)

## License

Proprietary software. Licensed for single-location use only. See [LICENSE](./LICENSE) for details.

## Version

Current version: 2.0.4
See [CHANGELOG](./CHANGELOG.md) for version history.
```

### Step 6: Add Railway Deployment Button

**Create:** `railway.json` (Railway template configuration)

```json
{
  "build": {
    "builder": "NIXPACKS",
    "buildCommand": "npm run install:all && npm run build"
  },
  "deploy": {
    "startCommand": "npm start",
    "restartPolicyType": "ON_FAILURE",
    "restartPolicyMaxRetries": 10
  }
}
```

**Create:** `railway.toml` (Service configuration)

```toml
[build]
builder = "nixpacks"
buildCommand = "npm run install:all && npm run build"

[deploy]
startCommand = "npm start"
restartPolicyType = "ON_FAILURE"
restartPolicyMaxRetries = 10

[[deploy.environmentVariables]]
name = "NODE_ENV"
value = "production"

[[deploy.environmentVariables]]
name = "DATABASE_PATH"
value = "/data/mcm.db"
```

**Note:** Railway template creation requires deploying once yourself first, then sharing the template link.

### Step 7: Version Tagging Strategy

**Use Git tags for releases:**

```bash
# Tag stable releases for customers
git tag -a v2.0.4 -m "Initial SaaS release - January 2026 cohort"
git push origin v2.0.4

# Future updates
git tag -a v2.1.0 -m "Added RepairDesk integration"
git push origin v2.1.0
```

**Customers on maintenance plan get:**
- Notifications when new versions are released
- Instructions to pull latest tag
- Support for updating their deployments

**Customers without maintenance:**
- Stuck on version they deployed with
- Can manually update, but no support from you

### Step 8: Documentation Structure

**Create `/docs` folder in `mcm-app-saas`:**

```
mcm-app-saas/
├── docs/
│   ├── SETUP_GUIDE.md           # Step-by-step deployment
│   ├── ENVIRONMENT_VARIABLES.md  # API key configuration
│   ├── INTEGRATIONS.md           # MyRepairApp, Syncro, Resend setup
│   ├── TROUBLESHOOTING.md        # Common issues & solutions
│   ├── UPDATING.md               # How to update to new versions
│   └── FAQ.md                    # Technical FAQ
├── server/
├── client/
├── README.md
├── LICENSE
└── railway.json
```

**Keep it simple:**
- Screenshots for non-technical users
- Copy/paste code examples
- Clear step numbers
- Links to external resources (Railway docs, Syncro API docs)

---

## Deployment Workflow for Customers

### Option A: Railway Deploy Button (Recommended)

**Customer clicks button → Railway handles everything:**
1. Creates Railway project
2. Prompts for environment variables (API keys)
3. Deploys app
4. Provides app URL

**You provide support for:**
- Configuring environment variables correctly
- Testing integrations
- First login

### Option B: Manual GitHub Fork + Railway Deploy

**Customer process:**
1. Fork `mcm-app-saas` to their own GitHub account
2. Connect Railway to their forked repo
3. Configure environment variables in Railway
4. Deploy

**Pros:**
- Customer has full control
- Can make their own modifications

**Cons:**
- More complex for non-technical users
- Support burden increases

**Recommendation:** Push Option A for first cohort (simpler).

---

## Keeping Repos in Sync

### Your Workflow Going Forward:

**When you add a feature to YOUR production (`mcm-app`):**

1. Develop and test in `mcm-app` (your private repo)
2. Ensure it works in your production environment
3. Once stable, copy changes to `mcm-app-saas`:
   - Remove any Geek2Go-specific code
   - Update to use environment variables
   - Test deployment from `mcm-app-saas`
4. Tag new release in `mcm-app-saas`
5. Notify customers on maintenance plan (new version available)

**Tools to help:**
- Use `git diff` to see changes between versions
- Create a script to copy specific files/folders
- Keep a CHANGELOG.md to track what changed

---

## Security Checklist Before Going Public

**Before making `mcm-app-saas` public:**

- [ ] Search entire codebase for "geek2go" (case-insensitive)
- [ ] Search for any email addresses
- [ ] Search for any phone numbers
- [ ] Search for any customer names
- [ ] Verify no `.env` file in repo
- [ ] Verify no `mcm.db` file in repo
- [ ] Verify `.gitignore` includes `.env` and `*.db`
- [ ] Test deployment from scratch on a fresh Railway account
- [ ] Verify no API keys hardcoded anywhere
- [ ] Check git history for sensitive commits (if any, squash and rewrite)
- [ ] Review all comments in code for sensitive info
- [ ] Check screenshots/images for customer data

**If you find anything sensitive in git history:**
```bash
# Start with fresh git history (nuclear option)
rm -rf .git
git init
git add .
git commit -m "Initial commit - MCM App v2.0.4 SaaS release"
git remote add origin https://github.com/yourusername/mcm-app-saas.git
git push -u origin main --force
```

---

## Repository Settings

**GitHub Settings for `mcm-app-saas`:**

### General
- [x] Public repository
- [x] Allow issues (for customer bug reports)
- [ ] Allow projects (not needed)
- [x] Allow discussions (optional - alternative to Discord)

### Branches
- Main branch: `main`
- Branch protection: Optional (you're the only contributor)

### Security
- [x] Enable Dependabot alerts
- [x] Enable Dependabot security updates
- [ ] Enable Dependabot version updates (optional - may create noise)

### Issues
- Create issue templates:
  - Bug report
  - Feature request
  - Support question (direct to Discord instead)

---

## License File

**Create:** `LICENSE` in `mcm-app-saas`

```
MCM App - Proprietary Software License

Copyright (c) 2025 Laura / Geek2Go

GRANT OF LICENSE:
This software is licensed, not sold. Upon payment of the license fee ($1,499),
you are granted a non-exclusive, non-transferable license to use this software
for a single business location.

PERMITTED USES:
- Deploy and use MCM App at one physical business location
- Modify the code for your own internal use
- Use for managing your own Managed Care customers

RESTRICTIONS:
- You may NOT resell, redistribute, or sublicense this software
- You may NOT use this for multiple locations without additional licenses
- You may NOT provide this software to other businesses or individuals
- Modified versions may NOT be distributed publicly

SUPPORT & UPDATES:
- Initial setup support included (90 days via cohort training)
- Ongoing updates require annual maintenance plan ($500/year)
- Software provided "as-is" without warranty

For full license terms, see LICENSE_FULL.md
```

---

## README Badges (Optional but Professional)

**Add to top of README in `mcm-app-saas`:**

```markdown
![Version](https://img.shields.io/badge/version-2.0.4-blue)
![License](https://img.shields.io/badge/license-Proprietary-red)
![Node](https://img.shields.io/badge/node-18+-green)
![Railway](https://img.shields.io/badge/deploy-Railway-purple)
```

Makes it look polished and official.

---

## Next Steps - Action Items

**Before January launch:**

1. **Create `mcm-app-saas` repository** on GitHub (public)
2. **Copy clean codebase** from `mcm-app` (exclude sensitive data)
3. **Create `.env.example`** with template variables
4. **Write customer-facing README** with deploy button
5. **Create `/docs` folder** with setup guides
6. **Add LICENSE file** with proprietary terms
7. **Test deployment** on fresh Railway account (verify it works!)
8. **Create Railway template** (one-click deploy button)
9. **Tag v2.0.4 release** (stable version for first cohort)
10. **Security audit** (search for any remaining sensitive data)

**Timeline:**
- Complete by mid-December
- Test with beta user (yourself on separate Railway account)
- Launch to first cohort in January

---

## Tips & Best Practices

**Keep it simple:**
- Don't over-complicate deployment
- Railway deploy button is easiest for customers
- Comprehensive docs reduce support burden

**Version control:**
- Tag every release (v2.0.4, v2.1.0, etc.)
- Keep CHANGELOG.md updated
- Customers on maintenance get notified of updates

**Support strategy:**
- Discord/Facebook group for peer support
- You handle complex issues (for customers with maintenance plan)
- Documentation should answer 80% of questions

**Future-proofing:**
- Keep `mcm-app-saas` generic (no shop-specific code)
- Make everything configurable via environment variables
- Document architectural decisions for future you

---

**Questions?** Review this doc before creating the repo. Once it's public, it's public forever (even if you delete it later, forks will exist).

---

**END OF STRATEGY DOCUMENT**
