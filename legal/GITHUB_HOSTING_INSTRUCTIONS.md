# How to Host Your License Agreement on GitHub

**File:** `license-agreement.html`
**Goal:** Get a public URL you can use in Stripe payment links

---

## Option 1: GitHub Pages (Recommended - Clean URL)

### Step 1: Create a New GitHub Repository

1. Go to https://github.com
2. Click the **+** icon (top right) → **New repository**
3. Repository name: `mcm-license`
4. Description: `MCM App Software License Agreement`
5. **Public** repository (must be public for GitHub Pages)
6. ✅ Check "Add a README file"
7. Click **Create repository**

### Step 2: Upload Your License Agreement

1. In your new repository, click **Add file** → **Upload files**
2. Drag and drop `license-agreement.html` from your computer
3. Commit message: "Add MCM App license agreement"
4. Click **Commit changes**

### Step 3: Enable GitHub Pages

1. In your repository, click **Settings** (top tabs)
2. Scroll down left sidebar → Click **Pages**
3. Under "Source":
   - Branch: Select **main** (or **master**)
   - Folder: Select **/ (root)**
4. Click **Save**

### Step 4: Wait for Deployment (1-2 minutes)

GitHub will build your site. After a minute, refresh the page.

You'll see a message:
**"Your site is live at https://[yourusername].github.io/mcm-license/"**

### Step 5: Get Your License URL

Your license agreement will be at:

**https://[yourusername].github.io/mcm-license/license-agreement.html**

Example:
- If your GitHub username is `laura-geek2go`
- URL: `https://laura-geek2go.github.io/mcm-license/license-agreement.html`

### Step 6: Use This URL in Stripe

Copy this URL and paste it into:
- Stripe payment link settings → Terms of Service URL

**Done!** ✅

---

## Option 2: GitHub Gist (Simpler, Longer URL)

### Step 1: Create a New Gist

1. Go to https://gist.github.com
2. Sign in with your GitHub account
3. Click **+ New gist** (top right, or just go to gist.github.com)

### Step 2: Add Your File

**Filename including extension:**
```
license-agreement.html
```

**File contents:**
- Open `license-agreement.html` on your computer
- Copy ALL the content (Cmd+A, Cmd+C)
- Paste into the large text box

**Description (optional):**
```
MCM App - Software License Agreement & Terms of Service
```

### Step 3: Create Public Gist

At the bottom:
- Click **Create public gist** (NOT secret gist)

### Step 4: Get the Raw URL

After creating:
1. You'll see your gist page
2. Click the **Raw** button (top right of your file)
3. Copy the URL from your browser

**Example URL:**
```
https://gist.githubusercontent.com/[username]/[gist-id]/raw/[commit-hash]/license-agreement.html
```

**Or use the shorter version:**
1. Go back to your gist (click browser back button)
2. Copy the main gist URL (looks like `https://gist.github.com/[username]/[gist-id]`)
3. Append `/raw` to the end

**Example short URL:**
```
https://gist.github.com/laura-geek2go/abc123def456/raw
```

### Step 5: Use This URL in Stripe

Copy the **Raw** URL and paste into Stripe payment link settings.

**Done!** ✅

---

## Which Option Should You Choose?

### Use **GitHub Pages** if:
- ✅ You want a cleaner, more professional URL
- ✅ You might add more pages later (FAQ, Privacy Policy, etc.)
- ✅ You want to customize the URL (can use custom domain later)

**Example URL:** `https://laura-geek2go.github.io/mcm-license/license-agreement.html`

### Use **GitHub Gist** if:
- ✅ You want the absolute fastest setup (2 minutes)
- ✅ You don't care about URL length
- ✅ This is the only file you need to host

**Example URL:** `https://gist.githubusercontent.com/laura-geek2go/abc123/raw/license-agreement.html`

---

## Testing Your Hosted License

After hosting, test it:

1. Open the URL in your browser
2. Verify the page loads correctly
3. Check it looks good on mobile (resize browser window)
4. Scroll through to ensure all sections are visible
5. Click the table of contents links (they should jump to sections)
6. Copy the URL - this is what you'll use in Stripe!

---

## Updating Your License in the Future

### If You Used GitHub Pages:

1. Go to your repository
2. Click on `license-agreement.html`
3. Click the **pencil icon** (Edit this file)
4. Make your changes
5. Scroll down → Commit changes
6. GitHub Pages auto-updates within 1-2 minutes

### If You Used GitHub Gist:

1. Go to your gist
2. Click **Edit**
3. Make your changes
4. Click **Update public gist**
5. Changes are live immediately

**The URL stays the same** - no need to update Stripe!

---

## Adding to Stripe Payment Link

### When Creating Payment Link:

**Scroll to bottom of payment link settings:**

**Terms of Service (optional):**
```
https://[your-github-url-here]/license-agreement.html
```

**Example:**
```
https://laura-geek2go.github.io/mcm-license/license-agreement.html
```

**Privacy Policy (optional):**
Leave blank for now (or create one later)

**What customers see at checkout:**
> "By completing your purchase you agree to these [Terms of Service]"

Clicking the link opens your license agreement in a new tab.

---

## Pro Tip: Custom Domain (Optional)

If you have a domain (like `mcm-app.com`), you can point it to GitHub Pages:

1. In your GitHub Pages settings → Custom domain
2. Enter your domain: `mcm-app.com` or `license.mcm-app.com`
3. Update DNS settings (CNAME record)
4. Your license becomes: `https://mcm-app.com/license-agreement.html`

**Much more professional!** But totally optional.

---

## Troubleshooting

### "404 - Page Not Found"
- Wait 2-3 minutes after enabling GitHub Pages (it needs time to build)
- Make sure repository is **public** (not private)
- Check filename is exactly `license-agreement.html` (case-sensitive)

### "Page looks broken or unstyled"
- Make sure you copied the ENTIRE HTML file (including `<!DOCTYPE html>` at top and `</html>` at bottom)
- Check that CSS is included (should be in `<style>` tags in the `<head>`)

### "Can't find GitHub Pages settings"
- Make sure repository is **public** (Settings → Pages only works on public repos)
- Look under Settings → Pages (left sidebar, scroll down)

---

## Quick Reference

### GitHub Pages URL Format:
```
https://[username].github.io/[repository-name]/[filename].html
```

### GitHub Gist Raw URL Format:
```
https://gist.githubusercontent.com/[username]/[gist-id]/raw/[filename].html
```

---

**Next Steps:**
1. Choose your hosting method (Pages or Gist)
2. Follow the steps above
3. Get your public URL
4. Add URL to Stripe payment links
5. Test the URL in your browser
6. You're done! ✅

---

**Need help?** Feel free to ask!
