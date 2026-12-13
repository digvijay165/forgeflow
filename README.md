<div align="center">

<a href="https://digvijayy.pages.dev/"><img src="docs/banner.svg" alt="ForgeFlow — simple billing for workshops and parts shops, with GST or without" width="100%"></a>

<br><br>

**Make a bill in seconds.** Type a part number, set the quantity, press <kbd>Enter</kbd> — the price fills in from your own MRP list.<br>
Print a **GST invoice** or a **simple bill without GST**, on any phone or computer in the shop. Works offline, costs ₹0 to host.

<br>

<a href="https://digvijayy.pages.dev/"><img src="https://img.shields.io/badge/Open_the_app-digvijayy.pages.dev-0f766e?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Open the app"></a>
&nbsp;
<a href="SETUP.md"><img src="https://img.shields.io/badge/Deploy_your_own-10_minutes-1c1917?style=for-the-badge&logo=cloudflare&logoColor=white" alt="Deploy your own"></a>

<br><br>

[![Cloudflare Pages](https://img.shields.io/badge/Cloudflare_Pages-F38020?style=flat-square&logo=cloudflarepages&logoColor=white)](https://pages.cloudflare.com/)
[![Cloudflare D1](https://img.shields.io/badge/Cloudflare_D1-F38020?style=flat-square&logo=cloudflare&logoColor=white)](https://developers.cloudflare.com/d1/)
[![Supabase Auth](https://img.shields.io/badge/Supabase_Auth-3FCF8E?style=flat-square&logo=supabase&logoColor=white)](https://supabase.com/auth)
[![Vanilla JS](https://img.shields.io/badge/Vanilla_JS-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](#-tech-stack)
[![Works offline](https://img.shields.io/badge/Works_offline-PWA-5A0FC8?style=flat-square&logo=pwa&logoColor=white)](#-tech-stack)
[![API tests](https://img.shields.io/badge/API_tests-8_passing-2ea44f?style=flat-square&logo=nodedotjs&logoColor=white)](test/api.test.mjs)
[![Hosting cost](https://img.shields.io/badge/Hosting_cost-₹0-2ea44f?style=flat-square)](#-free-plan-capacity)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)

<br>

[**Live app**](https://digvijayy.pages.dev/) · [**How to make a bill**](#-make-a-bill-in-4-steps) · [**Features**](#-features) · [**Deploy your own**](SETUP.md) · [**Report a bug**](https://github.com/digvijay165/forgeflow/issues)

</div>

<br>

<a href="https://digvijayy.pages.dev/"><img src="docs/screenshots/home.png" alt="ForgeFlow home screen: part search, New GST bill and New simple bill buttons, money to collect and recent bills" width="100%"></a>

<br>

## 🧾 Make a bill in 4 steps

<table>
<tr>
<td width="58%" valign="top">

<img src="docs/screenshots/bill-form.png" alt="New bill form: part search with a QTY box, three parts added, 5% discount on the whole bill and the total" width="100%">

</td>
<td width="42%" valign="top">

**1. Tap _New GST bill_ or _New simple bill_.**<br>
Change your mind? There's a *With GST / Without GST* switch at the top of every bill.

**2. Type the customer's name.**<br>
Old customers pop up — their phone and address fill in by themselves.

**3. Add parts.**<br>
Type a part number or name, set **QTY**, press <kbd>Enter</kbd>. The price comes from your MRP list. Add the same part again and its quantity goes up.

**4. Save & print.**<br>
Add a discount on the whole bill if you like, note any money received, then print or save as PDF for WhatsApp.

</td>
</tr>
</table>

### What the printed bill looks like

<table>
<tr>
<th width="50%">Without GST — simple bill</th>
<th width="50%">With GST — tax invoice</th>
</tr>
<tr>
<td valign="top"><img src="docs/screenshots/bill-simple.png" alt="Printed bill without GST: part no., description, qty, rate, amount, sub total and total" width="100%"></td>
<td valign="top"><img src="docs/screenshots/bill-gst.png" alt="Printed GST bill: GST column, CGST and SGST breakup, 5% discount, paid amount and balance due" width="100%"></td>
</tr>
</table>

<br>

## 📱 Made for the shop counter and the phone

<table>
<tr>
<td width="30%" valign="top"><img src="docs/screenshots/phone-home.png" alt="ForgeFlow on a phone: big buttons and a bottom menu bar" width="100%"></td>
<td width="70%" valign="top">

- **Big, clear buttons** and plain words — no training needed.
- **Bottom menu on phones**, side menu on computers.
- **Works without internet.** Bills are saved on the device first and sync when the connection is back.
- **Install it like an app** from the browser menu (*Add to Home screen*).
- **Hindi names print correctly** (Noto Sans Devanagari).
- **Every phone and PC in the shop sees the same bills** once you sign in.

</td>
</tr>
</table>

<br>

## ✨ Features

<table>
<tr>
<td width="33%" valign="top">

### ⚡ Fast billing
Search 60,000+ parts by number or name. Set the quantity in the **QTY** box and press <kbd>Enter</kbd>. Repeat parts add to the quantity.

</td>
<td width="33%" valign="top">

### 🧾 GST or simple bills
**With GST**: CGST / SGST / IGST and a tax table. **Without GST**: a plain bill with no tax lines. Both: discount %, round-off, amount in words, UPI QR.

</td>
<td width="33%" valign="top">

### 👷 Owner + staff
Staff make bills and take payments. Only the owner can delete, see reports and expenses, or change settings.

</td>
</tr>
<tr>
<td valign="top">

### 📦 Stock & purchases
Stock goes down with every bill and up with every purchase. Low-stock alerts and stock counts.

</td>
<td valign="top">

### 📊 Excel everywhere
Upload MRP lists from `.xlsx`, back up to Excel, and auto-save every bill to an Excel file or a OneDrive link.

</td>
<td valign="top">

### 💸 Free to run
Cloudflare Pages + D1 and Supabase Auth on free plans — no server to manage, no card needed.

</td>
</tr>
</table>

<details>
<summary><b>See every feature</b></summary>

<br>

| Area | What you get |
| --- | --- |
| **Billing** | Instant part lookup across several price lists · quantity box next to the search · type-and-Enter lines · labour, line discounts and a discount % on the whole bill · customer memory · estimates that convert to bills · part payments with balance due · copy a bill |
| **GST** | Each bill is **with GST** or **without GST** (simple bill) · choose the default in Business settings · MRP treated as tax-inclusive · CGST/SGST or IGST · GST breakup by rate · round-off and amount in words · print / Save as PDF |
| **Stock & money** | Stock falls with bills and rises with purchases · low-stock alerts · stock counts · supplier purchases with input GST · expenses by category |
| **Reports** *(owner)* | GST summary · GSTR-1 helpers (B2B list, B2C by rate) · day-by-day sales and collections · rough profit |
| **Team** | Email/password login · owner invites staff by email · staff limited to bills, stock, purchases and saved items |
| **Sharing & data** | WhatsApp and email summaries · CSV export · Excel backup and restore · auto-save to an Excel file or a OneDrive link |

</details>

<br>

## 🏗️ Architecture

The website is static files on Cloudflare Pages. A small API on **Pages Functions** checks the Supabase login token and reads and writes **D1** (SQLite). Each device keeps a full local copy, so the app opens instantly and keeps working offline.

```mermaid
flowchart TB
    UI["📱 💻 <b>ForgeFlow app</b> on each device<br/>local copy in localStorage + IndexedDB"]

    subgraph CF["☁️ Cloudflare — free plan"]
        direction LR
        Pages["<b>Pages</b><br/>static website"]
        API["<b>Pages Functions</b><br/>/api/*"]
        D1[("<b>D1</b><br/>shops · team · bills<br/>price lists")]
        API <--> D1
    end

    subgraph SB["🔐 Supabase — free plan"]
        direction LR
        Auth["<b>Auth</b><br/>email + password"]
        Old[("Original site's DB<br/>read once to move a shop")]
    end

    Pages -- "website files" --> UI
    UI -- "sync, with login token" --> API
    UI -- "sign in" --> Auth
    API -. "checks token with<br/>public signing keys" .-> Auth
    UI -. "first sign-in only" .-> Old
```

### How a bill syncs

```mermaid
sequenceDiagram
    autonumber
    participant A as Counter PC
    participant API as /api/sync
    participant DB as D1
    participant B as Owner's phone

    A->>A: Save bill (stored locally first)
    Note over A: ~2 s after the last edit
    A->>API: changes + last revision seen
    API->>API: Verify Supabase token, check owner/staff rules
    API->>DB: Write the batch in one statement (new revision)
    API-->>A: Everyone else's newer changes
    Note over B: On open, on returning to the app,<br/>or every 3 minutes while on screen
    B->>API: Last revision seen
    API-->>B: The new bill
```

One request both sends and receives, and devices only sync while the app is on screen — that is what keeps a busy shop well inside Cloudflare's free daily limit.

<br>

## 📈 Free plan capacity

| Resource | Free allowance | What it means for a workshop |
| --- | --- | --- |
| API requests | 100,000 / day | ~2 per app open + 1 every 3 min on screen → **roughly 400–500 devices used all day** |
| D1 storage | 500 MB per database, 5 GB per account | Bills are ~1–2 KB; a 65,000-part MRP list is **~0.9 MB** zipped |
| Website traffic | Unlimited | Static files don't count as requests |
| Logins | 50,000 monthly users | Supabase Auth free plan |

If the daily request limit is ever reached, the app keeps working offline and syncs again after midnight UTC (5:30 AM IST).

<br>

## 🛠️ Tech stack

| Layer | Built with |
| --- | --- |
| App | HTML5, CSS3, vanilla JavaScript — one page, no framework, no build step · simple, flat design with big touch targets and a bottom tab bar on phones |
| Fonts | Plus Jakarta Sans, with Noto Sans Devanagari so Hindi names print and display correctly |
| On the device | `localStorage` for bills, IndexedDB for price lists, a service worker for offline use |
| Excel | Native `.xlsx` reader and writer using `DecompressionStream` / a hand-written zip — no libraries |
| API | Cloudflare Pages Functions (`functions/api/[[path]].js`), Supabase JWT verified with WebCrypto against the project's JWKS |
| Database | Cloudflare D1 (SQLite): per-shop revision counter for sync, gzip-compressed price-list chunks |
| Login | Supabase Auth (email + password, password reset) |
| Tests | Node's built-in test runner against a local D1 (`wrangler pages dev`) |

<br>

## 📁 Project structure

```
forgeflow/
├── public/                     # The website (deployed as-is)
│   ├── index.html              # The whole app: UI, styles and logic
│   ├── js/cloud.js             # Login, roles, sync, price-list upload, moving a shop
│   ├── config.js               # Supabase login keys and API address
│   ├── sw.js · manifest.json   # Offline support and phone install
│   └── icon.svg
├── functions/api/[[path]].js   # The API (Cloudflare Pages Functions)
├── docs/                       # README banner and screenshots (not deployed)
├── schema.sql                  # D1 tables
├── wrangler.toml               # Cloudflare project + D1 binding
├── test/api.test.mjs           # End-to-end API tests
└── SETUP.md                    # Deploy your own copy
```

<br>

## 🚀 Getting started

**Just use it:** open **[digvijayy.pages.dev](https://digvijayy.pages.dev/)** and create an account. Shop owners from the [original edition](https://github.com/digvijay165/ForgeFlow-Workshop-Billing) simply sign in — their shop, team, bills and price lists move over automatically the first time.

**Run it locally**

```bash
git clone https://github.com/digvijay165/forgeflow.git
cd forgeflow
npm install
npm run db:local      # create the tables in a local D1
npm run dev           # http://localhost:8788
```

**Run the tests**

```bash
npm test
```

They start the API against a throwaway local database with a test signing key — nothing touches Cloudflare or Supabase.

**Deploy your own** — about 10 minutes, free, no card: see **[SETUP.md](SETUP.md)**. After that, publishing is one command:

```bash
npm install          # once, on a new computer
npx wrangler login   # once, to link your Cloudflare account
npm run deploy       # publishes public/ and the API
```

> [!NOTE]
> The Cloudflare project is not connected to GitHub, so merging a pull request does **not** update the live site by itself. Run `npm run deploy` from an up-to-date `main` after merging.

<br>

## 🔒 Security & privacy

- Every API request carries the Supabase login token; the API checks its signature, expiry and project before touching any data.
- A shop's bills and price lists are only readable by members of that shop. Staff cannot delete records or touch settings and expenses — enforced on the server, not just hidden in the app.
- Price lists are read in your browser and stored per shop; other shops can never see them.
- **Business settings → Download backup** gives you a full Excel copy of everything at any time.

<br>

## 🗺️ Roadmap

- [x] Cloud sync across devices and staff accounts
- [x] Stock, purchases, expenses and GST reports
- [x] Excel backup, restore and auto-save
- [x] Cloudflare Pages + D1 backend
- [x] Bills with or without GST, quantity box in the part search, whole-bill discount
- [x] Simple redesign for everyday use on phones and shop counters
- [ ] One-time invite codes for staff
- [ ] HSN codes on bills
- [ ] Send the bill PDF straight to WhatsApp

<br>

## 👤 Author

**Digvijay Singh** · [@digvijay165](https://github.com/digvijay165) · [Portfolio](https://digvijay165.github.io/portfolio/)

<div align="center">

<br>

If ForgeFlow helps your workshop, consider giving it a ⭐

</div>
