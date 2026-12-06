<div align="center">

# ✦ AURA
### 3D Mutual Fund Portfolio Intelligence

**A more visual way to understand your mutual fund portfolio.**

AURA transforms portfolio data into an interactive investment universe — bringing fund-level signals, historical NAV movement, and portfolio context together in one immersive dashboard.

<br />

![React](https://img.shields.io/badge/React-UI?style=for-the-badge&logo=react&logoColor=61DAFB&labelColor=101522&color=202B40)
![TypeScript](https://img.shields.io/badge/TypeScript-Language?style=for-the-badge&logo=typescript&logoColor=3178C6&labelColor=101522&color=202B40)
![Three.js](https://img.shields.io/badge/Three.js-3D%20visuals?style=for-the-badge&logo=threedotjs&logoColor=white&labelColor=101522&color=202B40)
![Vite](https://img.shields.io/badge/Vite-Tooling?style=for-the-badge&logo=vite&logoColor=646CFF&labelColor=101522&color=202B40)
![Netlify](https://img.shields.io/badge/Netlify-Functions?style=for-the-badge&logo=netlify&logoColor=00C7B7&labelColor=101522&color=202B40)

<br />

*Portfolio data meets spatial design, practical analytics, and a little bit of cosmic inspiration.*

</div>

---

## ◈ The idea

Most portfolio trackers present investments as rows, numbers, and charts. AURA takes a different approach.

It turns a collection of mutual funds into an **interactive 3D investment universe**. The portfolio sits at the centre, while each tracked fund occupies its own orbit. Visual signals make it easier to spot movement and areas worth a closer look, while focused analytics provide the detail behind the bigger picture.

AURA is built as a personal portfolio intelligence dashboard, with **Google Sheets remaining the source of truth** for the underlying tracking data.

## ✧ Explore the dashboard

### The 3D investment universe

The centre of the experience is a Three.js-powered solar-system visualisation:

- A luminous central object represents the overall portfolio.
- Ten orbiting fund nodes represent the tracked mutual funds.
- Colour-coded visual states help distinguish fund-level signals.
- Hover and click interactions make individual funds explorable.
- An interactive 2D radar view provides an alternative to the 3D scene.

### The dip & range matrix

A compact analytical view helps surface funds that may deserve attention:

- Highlights a fund when its NAV is at least **2% below its 10-day peak**.
- Shows 10-day highs and lows for short-term context.
- Includes historical purchase averages for comparison.

These are mathematical observations from the tracked data — not predictions or buy/sell instructions.

### Historical NAV explorer

Every fund can be explored beyond its latest value through an interactive historical chart. Switch between multiple time horizons to see how its NAV has moved:

`1M` · `3M` · `6M` · `1Y` · `ALL`

The historical view is designed to make longer-term movement accessible without crowding the main portfolio screen.

## ⌘ How the pieces connect

AURA separates the dashboard experience from the existing portfolio data workflow. The web application reads through a dedicated Apps Script adapter; it does not need to become the system that stores or maintains the underlying records.

```mermaid
flowchart TD
    U([User]) --> UI[React Dashboard\n3D Universe · Analytics · NAV Charts]
    UI -->|Google sign-in| AUTH[Netlify Authentication Function]
    UI --> API[Netlify Dashboard Function\nShort-lived Cache]
    AUTH -.-> GIS[Google Identity Services]
    API --> GAS[Google Apps Script\nRead-only Dashboard API]
    GAS --> SHEETS[(Google Sheets\nPortfolio & NAV History)]

    classDef user fill:#172033,stroke:#8aa4ff,color:#f5f7ff,stroke-width:1.5px;
    classDef app fill:#1b2940,stroke:#62d6c5,color:#f5f7ff,stroke-width:1.5px;
    classDef data fill:#302746,stroke:#bd9cff,color:#f5f7ff,stroke-width:1.5px;
    class U user;
    class UI,AUTH,API app;
    class GIS,GAS,SHEETS data;
```

**The guiding principle:** keep the existing data workflow intact and make the dashboard a read-only intelligence layer on top of it.

## ◌ The tracked fund universe

AURA currently brings together ten mutual funds across large-cap, mid-cap, small-cap, and blended categories.

| # | Fund | Category | AMFI scheme code |
|:--:|---|---|:---:|
| 01 | HDFC Mid-Cap Opportunities Fund | Mid Cap | `118989` |
| 02 | Nippon India Nifty Smallcap 250 Index Fund | Small Cap Index | `148519` |
| 03 | Nippon India Large Cap Fund | Large Cap | `118633` |
| 04 | Motilal Oswal Midcap Fund | Mid Cap | `127042` |
| 05 | Nippon India Growth Fund | Mid Cap | `118666` |
| 06 | SBI Large & Midcap Fund | Large & Mid Cap | `119721` |
| 07 | ICICI Prudential Bluechip Fund | Large Cap | `120586` |
| 08 | Kotak Emerging Equity Fund | Mid Cap | `119774` |
| 09 | Mirae Asset Large & Midcap Fund | Large & Mid Cap | `118835` |
| 10 | Nippon India Small Cap Fund | Small Cap | `118775` |

## ⛨ Privacy & data boundaries

AURA is designed to sit alongside the existing Google Sheets tracker, not replace it.

- **Read-only data access:** the dashboard uses a dedicated `DashboardApi.gs` adapter to retrieve portfolio information. It is designed not to modify sheet values, purchase history, formulas, or existing AMFI automation.
- **Google identity:** sign-in uses Google Identity Services, with token verification handled by the server-side functions.
- **Access allowlist:** dashboard access is restricted to Google accounts configured in the authorised email list.
- **Protected sessions:** authenticated sessions use signed, `HttpOnly`, `Secure`, `SameSite=Lax` cookies.
- **No separate portfolio database:** Google Sheets remains the source of truth; the dashboard uses a 90-second server-side cache to reduce repeated reads.

## ◇ Built with

| Layer | Technologies |
|---|---|
| Frontend | React, TypeScript, Vite, Tailwind CSS |
| 3D experience | Three.js, React Three Fiber, Drei |
| Charts & analytics | Recharts |
| Serverless layer | Netlify Functions |
| Identity | Google Identity Services |
| Portfolio data | Google Apps Script, Google Sheets, AMFI NAV data |

## ◍ Demo experience

AURA includes a **Demo Mode** so the visual dashboard can be explored without connecting live Google credentials. It provides a way to experience the 3D universe, historical charts, and alert matrix independently of the live data connection.

## ⚖️ Important note

AURA is a personal portfolio-visualisation and analytical tool. It is **not** a SEBI-registered investment adviser, and its indicators are not investment recommendations. Mutual fund investments are subject to market risks. Read all scheme-related documents carefully. Past performance is not indicative of future returns.

---

<div align="center">

**AURA** · See the portfolio beyond the numbers.

<sub>Designed for clarity. Built for exploration.</sub>

</div>
