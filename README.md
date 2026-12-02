# Syed Osman — Portfolio Website

A fast, offline-first, single-file portfolio website for **Syed Osman** (IT Support Manager in Hyderabad, India; Founder of **PRO SUPPORT** / **Pin Tech Software Solutions**; YouTube educator; and Windows tool builder).

## What This Site Is

- **File:** `index.html` (single self-contained HTML file with inline CSS and inline SVG)
- **Zero External Dependencies:** No CDNs, no external fonts, no JavaScript frameworks, and no analytics or trackers.
- **Design:** Dark navy + gold accent palette matching **Pro Assets Manager** branding, responsive on desktop and mobile.
- **Sections:**
  - **Hero:** Syed Osman — IT Support Manager & creator of free tools for small businesses, highlighting core areas (*IT Support, Managing Servers, Remote Support, Network & VPN Connection, Building Free Tools for Users*).
  - **My Tools:** Cards for **ProClean v1.1.0**, **ProFix v1.0.0**, and **Pro Assets Manager v1.1.0** (with one-time pricing tiers and download links).
  - **PRO SUPPORT Services:** 24x7 doorstep IT services in Hyderabad & remote support across India (Computer/Laptop Repair, CCTV, Networking, VPN/Remote Work, Backup/Recovery, Software & Business Email) with direct WhatsApp contact (`wa.me/916303358541`).
  - **YouTube:** **PRO SUPPORT** (`@prosupport365`) and **TechChannel 2.0** (`@techchannel2.0`).
  - **Experience:** Timeline — IT Support Manager, Datasoft Comnet (Mar 2026–Present); IT Consultant, 365 Admin Support (Nov 2022–Feb 2026); Server Support Engineer, Synergy Systems (earlier role). Includes a note that the CV lists different dates for the Datasoft / 365 roles.
  - **Education & Certifications:** BCA (Dr. B. R. Ambedkar Open University, May 2025), CCNA 200-301 (May 2021), Advance Computer Hardware (May 2021), Be10x AI Tools Workshop (Jun 2025); currently learning Generative AI via LinkedIn Learning, IBM SkillsBuild, and Google.
  - **Skills:** Technical skills (troubleshooting, system optimization, hardware repair, networking, Active Directory / Group Policy, DNS/DHCP, VPN, firewalls, Microsoft 365, servers, remote support, licensing, printers, CCTV) and languages (English, Hindi, Telugu).
  - **Blog & Writing:** PRO SUPPORT blog (`prosupport365.blogspot.com`) — links only to the blog homepage and the Services page; topics covered include slow PC / disk usage, SSD vs HDD, battery health, Windows 11, GTA 6, system design, and ProFix.
  - **Contact:** Hyderabad (Falaknuma), phone +91 63033 58541, WhatsApp, email hdd.syedosman@gmail.com, LinkedIn, GitHub, and both YouTube channels.
  - **About & Footer:** Verified bio, contact links, offline-first note, and 2026 copyright.

## How to Preview Locally

1. Open `/home/hatch/workspace/business/portfolio/index.html` directly in any modern browser (Chrome, Edge, Firefox, Safari).
2. Or serve the `business/` parent directory over a local HTTP server if you also want to test the relative download link (`../it-asset-tool/ProAssetsManager.exe`):
   ```bash
   cd /home/hatch/workspace/business
   python3 -m http.server 8080
   ```
   Then visit `http://localhost:8080/portfolio/` in your browser.

> **Note on Relative Links:** Inside `index.html`, the **Pro Assets Manager** download button points to `../it-asset-tool/ProAssetsManager.exe` (and the full features link points to `../it-asset-tool/marketing/index.html`). When you publish `portfolio/index.html` by itself to a web host later, either upload `ProAssetsManager.exe` to a GitHub Release / download host and update that `href`, or host the `it-asset-tool` folder alongside `portfolio/`.

---

## How to Publish Later (Manual Steps — Not Published Yet)

### Option 1: GitHub Pages (Free, Recommended)

1. Sign in to GitHub (`@syedosman07866`) and create a new public repository (e.g., `portfolio` or `syedosman07866.github.io`).
2. Upload `index.html` (and update the `ProAssetsManager.exe` link to a hosted GitHub Release URL if you want visitors on the web to download the `.exe`).
3. Go to **Repository Settings → Pages**.
4. Under **Build and deployment → Source**, select **Deploy from a branch**, pick `main` and `/ (root)`, then click **Save**.
5. Wait 1–2 minutes; your site will be live at `https://syedosman07866.github.io/portfolio/` (or `https://syedosman07866.github.io/`).

### Option 2: Netlify (Free Drag-and-Drop or CLI)

1. Go to [app.netlify.com](https://app.netlify.com) and sign in.
2. Click **Add new site → Deploy manually**.
3. Drag and drop the `portfolio/` folder (containing `index.html`) into the upload zone.
4. Netlify immediately generates a live HTTPS URL (and you can set a custom site name under **Site configuration → Change site name**).

### Option 3: Blogger Static Page (`prosupport365.blogspot.com`)

1. Sign in to Blogger and open the **PRO SUPPORT** blog dashboard.
2. Go to **Pages → New Page** (or **Posts → New Post**).
3. Switch the editor from **Compose view** to **HTML view** (`<>`).
4. Paste the `<style>...</style>` block and the `<main>...</main>` body sections from `index.html` (omit the outer `<!DOCTYPE html>`, `<head>`, and `<body>` wrapper tags so Blogger's theme wrapper stays intact).
5. Preview carefully to verify the Blogger theme CSS does not override your layout, then click **Publish** when ready.
