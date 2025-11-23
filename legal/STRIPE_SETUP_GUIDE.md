# Stripe Setup Guide - MCM App SaaS Launch

**Created:** November 25, 2025
**Purpose:** Step-by-step instructions for setting up Stripe products and payment links

---

## Quick Overview

You need to create **3 products** in Stripe:

1. **MCM App License - Launch Special** ($1,499 one-time) - First 10 customers
2. **MCM App License - Regular** ($2,500 one-time) - After launch special ends
3. **Annual Maintenance Plan** ($500/year recurring) - Optional add-on

---

## Step 1: Log Into Stripe

1. Go to https://dashboard.stripe.com
2. Log in with your Stripe account
3. **IMPORTANT:** Make sure you're in **LIVE MODE** (not test mode)
   - Toggle in top-right corner should say "Live" (not "Test")

---

## Step 2: Create Product #1 - Launch Special License

### Navigate to Products
1. Left sidebar → **Product catalog** → **Products**
2. Click **+ Add product** (top right)

### Product Details
**Name:** `MCM App License - Launch Special`

**Description:**
```
Self-hosted Managed Care Manager platform for computer repair shops. Includes:
- Complete MCM App software license (perpetual)
- Technical setup & deployment support
- 6-week group cohort training program
- Discord/Facebook community access (unlimited)
- Sales, support, and marketing documentation

Launch special pricing - first 10 customers only!
```

**Image:** Upload MCM App logo (optional but recommended)

### Pricing
Click **Add another price**

**Price:** `1499.00`

**Billing period:** `One time` (select from dropdown)

**Currency:** `USD`

**Price description (optional):** Leave blank

Click **Add pricing**

### Save Product
Click **Save product** (top right)

### Copy Payment Link
1. After saving, you'll see the product page
2. Under "Pricing" section, find your $1,499 price
3. Click the **⋮** (three dots) menu next to the price
4. Select **Create payment link**

**Payment Link Settings:**

**Quantity:**
- Default quantity: `1`
- Allow customers to adjust quantity: ❌ **Unchecked**

**Collect customer information:**
- ✅ **Name** (required)
- ✅ **Email** (required)
- ✅ **Phone number** (optional)
- ✅ **Billing address** (required - needed for tax if applicable)
- ✅ **Shipping address** (unchecked - not needed)

**After payment:**
- Select: `Show a confirmation page`
- Custom message:
```
Thank you for purchasing MCM App! 🎉

You'll receive an onboarding email within 24 hours with:
- Welcome packet & next steps
- Discord/Facebook group invite
- Cohort schedule (starts January 2026)
- Setup checklist

Questions? Reply to your confirmation email or contact laura@geek2gomn.com

We're excited to work with you!
```

**Promotion codes:**
- ✅ **Allow promotion codes** (in case you want to offer discounts later)

**Terms of Service & Privacy Policy:**
- Leave blank for now (or add if you have URLs)

Click **Create link**

### Save the Payment Link
**IMPORTANT:** Copy and save this link somewhere safe!

Format: `https://buy.stripe.com/xxxxxxxxxxxxx`

**Label it:** "MCM App - Launch Special ($1,499) - First 10 Customers"

---

## Step 3: Create Product #2 - Regular License

**Repeat Step 2 with these changes:**

### Product Details
**Name:** `MCM App License`

**Description:**
```
Self-hosted Managed Care Manager platform for computer repair shops. Includes:
- Complete MCM App software license (perpetual)
- Technical setup & deployment support
- 6-week group cohort training program
- Discord/Facebook community access (unlimited)
- Sales, support, and marketing documentation

Regular pricing.
```

### Pricing
**Price:** `2500.00`

**Billing period:** `One time`

**Currency:** `USD`

### Payment Link
Same settings as Launch Special, but update custom message:

```
Thank you for purchasing MCM App! 🎉

You'll receive an onboarding email within 24 hours with:
- Welcome packet & next steps
- Discord/Facebook group invite
- Next cohort schedule
- Setup checklist

Questions? Reply to your confirmation email or contact laura@geek2gomn.com

We're excited to work with you!
```

### Save the Payment Link
**Label it:** "MCM App - Regular Price ($2,500)"

---

## Step 4: Create Product #3 - Annual Maintenance

### Navigate to Products
1. Product catalog → Products
2. Click **+ Add product**

### Product Details
**Name:** `MCM App - Annual Maintenance Plan`

**Description:**
```
Annual maintenance and support for MCM App. Includes:
- Software updates and new features
- Bug fixes and security patches
- Integration updates (MyRepairApp, Syncro API changes)
- Email support (48-72hr response time)
- Priority access to new features

Subscription renews annually. Cancel anytime.
```

### Pricing
Click **Add another price**

**Price:** `500.00`

**Billing period:** `Yearly` (select from dropdown)

**Currency:** `USD`

**Free trial:** `0 days` (leave at zero - no trial)

**Price description (optional):** Leave blank

Click **Add pricing**

### Save Product
Click **Save product**

### Copy Payment Link
1. Under "Pricing" section, find your $500/year price
2. Click **⋮** menu → **Create payment link**

**Payment Link Settings:**

**Quantity:**
- Default quantity: `1`
- Allow customers to adjust quantity: ❌ **Unchecked**

**Collect customer information:**
- ✅ **Name** (required)
- ✅ **Email** (required)
- ✅ **Phone number** (optional)
- ✅ **Billing address** (required)

**After payment:**
- Select: `Show a confirmation page`
- Custom message:
```
Thank you for adding Annual Maintenance! 🎉

Your maintenance plan is now active for 12 months. You'll receive:
- Email notifications when updates are available
- Priority support via email
- Access to new features as they're released

Your subscription will auto-renew annually. You can cancel anytime from your customer portal.

Questions? Contact laura@geek2gomn.com
```

**Promotion codes:**
- ✅ **Allow promotion codes**

Click **Create link**

### Save the Payment Link
**Label it:** "MCM App - Annual Maintenance ($500/year)"

---

## Step 5: Enable Customer Portal (For Subscriptions)

### Navigate to Customer Portal
1. Left sidebar → **Settings** (gear icon at bottom)
2. Under "Billing" → **Customer portal**

### Activate Portal
If not already activated:
1. Click **Activate test link** (if in test mode) OR
2. Click **Activate** (if in live mode)

### Portal Settings

**Customer information:**
- ✅ Allow customers to update email address
- ✅ Allow customers to update billing address

**Payment methods:**
- ✅ Allow customers to update payment methods
- ❌ Allow customers to remove payment methods (keep unchecked - they need payment method for subscription)

**Invoices:**
- ✅ Allow customers to view invoice history

**Subscriptions:**
- ✅ Allow customers to cancel subscriptions
- When customer cancels: **Cancel at end of billing period** (they keep access until renewal date)
- ✅ Require customers to provide a cancellation reason

**Cancellation reasons (optional):**
- Too expensive
- Not using the service
- Switching to competitor
- Technical issues
- Other

**Business information:**
- Business name: `Geek2Go` (or your legal entity)
- Support email: `laura@geek2gomn.com`
- Support phone: (optional)

**Branding:**
- Upload your logo
- Choose brand color: (use your brand color hex code)
- Button text color: White or auto

Click **Save**

### Copy Customer Portal Link
After saving, you'll see:
`https://billing.stripe.com/p/login/xxxxxxxxxxxxx`

**Save this link** - you'll send it to customers so they can manage their subscription.

---

## Step 6: Configure Email Receipts

### Navigate to Email Settings
1. Settings → **Emails**

### Enable These Emails

**Successful payments:**
- ✅ Enabled
- Sends receipt immediately after payment

**Failed payments:**
- ✅ Enabled
- Alerts customer if subscription renewal fails

**Upcoming invoices:**
- ✅ Enabled
- Send: `7 days` before renewal
- Reminds customers of upcoming charge

**Refunds:**
- ✅ Enabled

**Subscription canceled:**
- ✅ Enabled

### Customize Email Branding
**Business name:** `Geek2Go` or `MCM App`

**Support email:** `laura@geek2gomn.com`

**Logo:** Upload your logo (appears in receipts)

**Accent color:** Your brand color

Click **Save**

### Test Email
Click **Send test email** to see what customers will receive.

---

## Step 7: Set Up Tax Collection (If Required)

### Do You Need to Collect Sales Tax?

**Check your state requirements:**
- Some states require sales tax on SaaS products
- Consult your accountant or CPA
- Common taxable states: Texas, Pennsylvania, Ohio, Washington, Tennessee

**If you need to collect tax:**

1. Settings → **Tax**
2. Click **Enable Stripe Tax**

**What Stripe Tax does:**
- Automatically calculates sales tax based on customer location
- Adds correct tax to checkout
- Provides tax reports for filing
- **Cost:** 0.5% + $0.10 per transaction with tax calculated

**Example:**
- $1,499 license sale with tax
- Stripe Tax fee: ~$7.50
- Worth it to stay compliant!

**If you DON'T need to collect tax:**
- Leave tax disabled
- Still consult accountant to be sure

---

## Step 8: Test Your Payment Links (IMPORTANT!)

### Switch to Test Mode
1. Toggle to **Test mode** (top right)
2. Recreate all 3 products in test mode with same settings

### Test Each Payment Link
**For one-time payments (license):**
1. Click your test payment link
2. Use test card: `4242 4242 4242 4242`
3. Expiry: Any future date (e.g., `12/25`)
4. CVC: Any 3 digits (e.g., `123`)
5. ZIP: Any 5 digits (e.g., `55555`)
6. Complete checkout

**Verify:**
- ✅ Payment succeeds
- ✅ Receipt email sent
- ✅ Confirmation page shows your custom message
- ✅ Customer appears in Stripe dashboard

**For subscription (maintenance):**
1. Same test process
2. Verify subscription created (not just one-time charge)
3. Check customer portal link works

### Switch Back to Live Mode
After testing, switch back to **Live mode** for real payments.

---

## Step 9: Organize Your Links

Create a document with all your payment links:

### Your MCM App Payment Links

**Launch Special (First 10 Customers - $1,499):**
`https://buy.stripe.com/xxxxxxxxxxxxx`

**Regular Price ($2,500):**
`https://buy.stripe.com/xxxxxxxxxxxxx`

**Annual Maintenance ($500/year):**
`https://buy.stripe.com/xxxxxxxxxxxxx`

**Customer Portal (Manage Subscription):**
`https://billing.stripe.com/p/login/xxxxxxxxxxxxx`

---

## Step 10: Create Email Templates

### After Discovery Call - Ready to Purchase

**Subject:** MCM App - Ready to Get Started!

```
Hi [Name],

Thanks for joining the discovery call! I'm excited to work with you.

Here's your payment link to secure your spot in the January 2026 cohort:

🎉 LAUNCH SPECIAL: $1,499 (First 10 customers only!)
[LAUNCH SPECIAL PAYMENT LINK]

What happens after payment:
1. You'll receive a confirmation email immediately
2. Welcome packet arrives within 24 hours
3. Discord/Facebook group invite
4. Cohort schedule & prep checklist

OPTIONAL: Add Annual Maintenance Plan ($500/year)
[MAINTENANCE PAYMENT LINK]

Includes ongoing updates, support, and new features. You can add this now or later.

BONUS: Don't forget to use my Syncro referral link when setting up (we BOTH get $500 gift cards after 6 months!):
https://refer.syncromsp.com/l/1LAUR45/

Questions? Just reply to this email.

Looking forward to working with you!

Laura
Geek2Go / MCM App
```

### After Launch Special Ends (Customer #11+)

Same email template, but use **Regular Price** link and update text:

```
🎯 REGULAR PRICE: $2,500
[REGULAR PRICE PAYMENT LINK]
```

### Maintenance Upsell (After 6 Weeks)

**Subject:** Keep Your MCM App Updated - Annual Maintenance

```
Hi [Name],

Your 6-week training program is wrapping up - congrats on launching your Managed Care program!

If you'd like to continue receiving:
✅ Software updates & new features
✅ Bug fixes & security patches
✅ Integration updates (MyRepairApp, Syncro API changes)
✅ Email support from me

Add the Annual Maintenance Plan ($500/year):
[MAINTENANCE PAYMENT LINK]

If you prefer to go solo, that's totally fine too! You keep MCM App forever and can always add maintenance later if needed.

Thanks for being part of the first cohort!

Laura
```

---

## Step 11: Track Sales & Payments

### View Payments
1. Dashboard → **Payments**
2. Filter by product if needed
3. Export to CSV for accounting

### View Subscriptions
1. Dashboard → **Subscriptions**
2. See active, canceled, past_due
3. Monitor renewals

### View Customers
1. Dashboard → **Customers**
2. Click customer name to see:
   - Payment history
   - Active subscriptions
   - Lifetime value

### Create Simple Tracking Sheet

**Google Sheet:**

| Customer | Shop Name | Purchase Date | Product | Amount | Status | Cohort | Notes |
|----------|-----------|---------------|---------|--------|--------|--------|-------|
| John Smith | John's Repair | 2026-01-05 | Launch Special | $1,499 | Paid | Jan 2026 | Added maintenance |
| Jane Doe | Tech Shop | 2026-01-10 | Launch Special | $1,499 | Paid | Jan 2026 | |

Update weekly from Stripe dashboard.

---

## Stripe Fees Reference

### Standard Pricing (US)
**Per successful transaction:**
- 2.9% + $0.30 per charge

**Examples:**
- $1,499 license: **$43.77 fee** (you get $1,455.23)
- $2,500 license: **$72.80 fee** (you get $2,427.20)
- $500 maintenance: **$14.80 fee** (you get $485.20)

### Failed Payments
- No fee for failed payments
- Automatic retries for subscriptions (no additional fee)

### Refunds
- Stripe fee is NOT refunded
- You get back the amount minus original fee
- Example: Refund $1,499 → you return $1,455.23 (customer gets full $1,499)

---

## Issuing Refunds (If Needed)

### Money-Back Guarantee (50% Refund)

**If customer qualifies for 50% guarantee:**
1. Dashboard → Payments
2. Find original payment ($1,499 or $2,500)
3. Click payment → Refund
4. Select **Partial refund**
5. Amount: `749.50` (for $1,499) or `1250.00` (for $2,500)
6. Reason: "Money-back guarantee - met requirements but didn't achieve revenue target"
7. Click **Refund**

**Note:** Stripe fee is not refunded on partial refunds.

### Full Refund (Before Deployment)

**If customer cancels before deployment:**
1. Full refund minus $250 admin fee
2. Original payment: $1,499
3. Refund amount: `1249.00` ($1,499 - $250)
4. Follow same process as above, use partial refund

---

## Security & Best Practices

### Enable Two-Factor Authentication
1. Settings → **Security**
2. Enable 2FA (required!)
3. Use authenticator app (Google Authenticator, Authy)

### Don't Share Login
- Never share Stripe login credentials
- If you need help, use Stripe support chat

### Monitor for Fraud
- Stripe has built-in fraud detection
- If payment is flagged, Stripe will alert you
- Review suspicious transactions before fulfilling

### Backup Data
- Export payments monthly (CSV)
- Keep records for taxes/accounting
- Stripe retains data, but good to have backup

---

## Troubleshooting Common Issues

### Customer's Card Declined
**Reasons:**
- Insufficient funds
- Card expired
- Bank flagged as fraud (large purchase)

**Solution:**
- Ask customer to contact their bank
- Try different card
- Can create manual invoice if needed

### Subscription Renewal Failed
**Stripe auto-retries:**
- Day 1: Immediate retry
- Day 3: Retry
- Day 5: Retry
- Day 7: Cancel subscription (you can manually recover)

**You'll receive email** - reach out to customer to update payment method.

### Wrong Payment Link Sent
- No problem! Issue refund
- Send correct payment link
- Customer repays with correct link

---

## Quick Checklist - Before Going Live

- [ ] Created "MCM App License - Launch Special" product ($1,499 one-time)
- [ ] Created "MCM App License" product ($2,500 one-time)
- [ ] Created "Annual Maintenance Plan" product ($500/year recurring)
- [ ] Generated payment links for all 3 products
- [ ] Enabled customer portal for subscription management
- [ ] Configured email receipts with branding
- [ ] Enabled Stripe Tax (if required in your state)
- [ ] Tested all payment links in test mode
- [ ] Switched to live mode
- [ ] Saved all payment links in secure document
- [ ] Created email templates with payment links
- [ ] Enabled 2FA on Stripe account
- [ ] Ready to send first discovery call follow-up!

---

**All set!** Your Stripe account is ready to accept payments for MCM App. 🎉

**Questions?** Stripe has excellent support via chat in the dashboard.

---

**Last Updated:** November 25, 2025
