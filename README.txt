# 🛡️ OSHA Regulation Lookup — Facilities Team

A fully self-contained, interactive web app for Facilities Teams to search, read, and understand OSHA regulations. No server, no backend, no build step required — just one HTML file that works on any device, online or offline once loaded.

## 🚀 Live URL (after GitHub Pages deployment)

> `https://<your-username>.github.io/osha-regulation-lookup/`

---

## 📦 What's Included

```
osha-regulation-lookup/
├── index.html    # Complete self-contained app (HTML + CSS + JS + all data)
├── .nojekyll     # Prevents GitHub Pages from running Jekyll on your HTML
└── README.md     # This file
```

---

## ✨ Features

| Feature | Description |
|---|---|
| 🔍 **Live Search** | Search by CFR number, keyword, or topic across all regulations |
| 🏷️ **Category Filters** | Filter by PPE, Electrical, LOTO, Emergency Prep, Recordkeeping, and more |
| 📋 **Plain-English Summaries** | Every regulation broken into simple bullet points |
| 📄 **Full Official Text** | Key subsections of the actual CFR language |
| ✅ **Employer Duties** | Bulleted list of what employers must do |
| 👷 **Employee Rights** | Bulleted list of employee rights and responsibilities |
| ☑️ **Compliance Checklist** | Actionable to-do checklist with checkboxes (saved per session) |
| ⭐ **Bookmarks / Favorites** | Save frequently used regulations (persists via localStorage) |
| ⚠️ **Penalty Info** | Max OSHA fine displayed per regulation |
| 🗓️ **Last Updated Date** | Federal Register last-amended date on every regulation |
| 🧠 **Quiz Mode** | Knowledge check — test your team's regulatory awareness |
| 📋 **Copy Citation** | One-click copy of the official CFR citation |
| 🖨️ **Print / Export** | Clean single-regulation printable layout |
| 📲 **QR Code + Mobile Share** | Auto-generated QR code, Copy Link, Add-to-Home-Screen guide |

---

## 🛠️ How to Deploy on GitHub Pages

### Step 1 — Create a Repository

1. Go to [github.com](https://github.com) → click **"+"** → **"New repository"**
2. Name it: `osha-regulation-lookup`
3. Set visibility to **Public**
4. Click **"Create repository"**

### Step 2 — Upload Files

1. On the new repo page, click **"uploading an existing file"**
2. Drag and drop `index.html` and `README.md`
3. Create `.nojekyll`: click **"Create new file"**, name it `.nojekyll`, leave it empty, commit it
4. Commit message: `Initial release` → **"Commit changes"**

### Step 3 — Enable GitHub Pages

1. Go to **Settings** → **Pages** (left sidebar)
2. Under **Branch**, select `main` and `/ (root)`
3. Click **Save**
4. Wait ~60 seconds — your live URL appears at the top of the Pages settings

### Step 4 — Share It

- Paste the live URL into Microsoft Teams, Outlook, or your company intranet
- Use the built-in QR code (in the app's 📲 Mobile Access panel) to generate a scannable code from the live URL
- Staff can add it to their phone Home Screen for instant one-tap access

---

## ✏️ How to Add or Update Regulations

All regulation data is in the `const regulations = [...]` array inside `index.html`. Open the file in any text editor (VS Code, Notepad) and follow this structure:

```js
{
  id: "1910.147",
  citation: "29 CFR 1910.147",
  title: "Control of Hazardous Energy (Lockout/Tagout)",
  category: "Equipment & Machinery",
  categoryColor: "#117A65",
  description: "One-sentence plain-English overview.",
  penalty: "$16,550",
  lastUpdated: "September 1, 1989",
  summary: [
    "Bullet point 1 — plain English explanation",
    "Bullet point 2",
  ],
  officialText: "Official CFR text here...",
  employerDuties: ["Duty 1", "Duty 2"],
  employeeRights: ["Right 1", "Right 2"],
  compliance: ["Action 1", "Action 2"],
  related: ["1910.333", "1910.212"],
  penaltyDetail: {
    serious: "$16,550",
    willful: "$165,514",
    repeat: "$165,514",
    other: "$16,550"
  }
}
```

After editing, re-upload `index.html` to GitHub. The live site updates within ~60 seconds.

---

## 📚 Regulations Covered

| Category | CFR Sections |
|---|---|
| Walking & Working Surfaces | 1910.22, 1910.23, 1910.28, 1910.29 |
| Personal Protective Equipment | 1910.132, 1910.133, 1910.134, 1910.135, 1910.136, 1910.138 |
| Electrical Safety | 1910.303, 1910.305, 1910.333, 1910.334, 1910.335 |
| Hazard Communication | 1910.1200, 1910.95, 1910.120 |
| Equipment & Machinery | 1910.147, 1910.178, 1910.212, 1910.243 |
| Emergency Preparedness | 1910.38, 1910.39, 1910.151, 1910.157 |
| Recordkeeping | 1904.4, 1904.7, 1904.29, 1904.39, 1904.40, 1904.41 |
| Construction | 1926.502, 1926.503, 1926.20 |

---

## ⚖️ Disclaimer

This app is for **informational and training purposes only**. It does not constitute legal advice. Regulations and penalty amounts are subject to change. Always verify current regulatory text at [ecfr.gov](https://www.ecfr.gov) and consult a qualified safety professional or legal counsel for compliance decisions.

---

## 📄 Attribution

**Facilities Safety Program Office**  
Effective: June 1, 2026 | Rev. 1.0  
Based on eCFR Title 29 (OSHA) | Penalty amounts per OSHA FY2024 penalty schedule  
For internal use and distribution — all Facilities personnel.
