<a id="top"></a>

<h1 align="center">Hi, I'm Kelsey Saul 👋</h1>

<p align="center">
  <a href="https://www.kelseysaul.dev/">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&pause=1000&color=61DAFB&center=true&vCenter=true&width=600&lines=Lead+UI%2FUX+Designer;Full-Stack+Web+Developer;Figma+%E2%86%92+React+%E2%86%92+NestJS+%E2%86%92+Kotlin;Fleet-tracking+%7C+Fintech+%7C+Payments" alt="Lead UI/UX Designer, Full-Stack Web Developer, Figma to React to NestJS to Kotlin" />
  </a>
</p>

<p align="center">
  I design and build products end-to-end, from Figma prototypes to production React, NestJS and Kotlin apps, with a focus on fleet-tracking, fintech and payments tools for East African users.
</p>

<p align="center">
  <a href="https://www.kelseysaul.dev/"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/kelsey-nakitare-72562b1a8/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://www.kelseysaul.dev/pricing"><img src="https://img.shields.io/badge/Work_with_me-22C55E?style=for-the-badge&logo=handshake&logoColor=white" alt="Work with me" /></a>
</p>

<p align="center">
  <a href="#featured-work"><b>Featured work</b></a> ·
  <a href="#more-projects"><b>More projects</b></a> ·
  <a href="#tech-stack"><b>Tech stack</b></a> ·
  <a href="#about-me"><b>About me</b></a>
</p>

---

<a id="featured-work"></a>

### 🧭 Featured work

<sub>Tap a project to jump to its screens, what I built and how it's put together.</sub>

<table>
  <tr>
    <td align="center" width="33%">
      <a href="#myboma"><img src="assets/myboma-hero.webp" alt="MyBoma" /></a>
      <br /><a href="#myboma"><b>MyBoma</b></a>
      <br /><sub>Property management SaaS</sub>
    </td>
    <td align="center" width="33%">
      <a href="#venus"><img src="venus-livemap.png" alt="Venus" /></a>
      <br /><a href="#venus"><b>Venus</b></a>
      <br /><sub>Fleet management, 600+ vehicles</sub>
    </td>
    <td align="center" width="33%">
      <a href="#carpool"><img src="assets/carpool-v2-overview.webp" alt="Carpool" /></a>
      <br /><a href="#carpool"><b>Carpool</b></a>
      <br /><sub>Internal ride and fleet dispatch</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <a href="#gregs-veld-safaris"><img src="greg.png" alt="Greg's Veld Safaris" /></a>
      <br /><a href="#gregs-veld-safaris"><b>Greg's Veld Safaris</b></a>
      <br /><sub>Safari booking platform</sub>
    </td>
    <td align="center">
      <a href="#trackalways-africa"><img src="Screenshot 2026-07-29 150206.png" alt="Trackalways Africa" /></a>
      <br /><a href="#trackalways-africa"><b>Trackalways Africa</b></a>
      <br /><sub>Telematics company website</sub>
    </td>
    <td align="center">
      <a href="#kenya-science-leadership-programme"><img src="Screenshot 2026-07-29 153756.png" alt="Kenya Science Leadership Programme" /></a>
      <br /><a href="#kenya-science-leadership-programme"><b>KSLP</b></a>
      <br /><sub>National programme web revamp</sub>
    </td>
  </tr>
</table>

---

<a id="myboma"></a>

#### 🏠 [MyBoma · Property management for Kenyan landlords](https://myboma.org)

<p>
  <a href="https://myboma.org"><img src="https://img.shields.io/badge/Live-myboma.org-22C55E?style=flat-square" alt="Live at myboma.org" /></a>
  <img src="https://img.shields.io/badge/React_19-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React 19" />
  <img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white" alt="Express" />
  <img src="https://img.shields.io/badge/Neon_Postgres-00E599?style=flat-square&logo=postgresql&logoColor=black" alt="Neon Postgres" />
  <img src="https://img.shields.io/badge/M--Pesa_Daraja-4CAF50?style=flat-square" alt="M-Pesa Daraja" />
  <img src="https://img.shields.io/badge/Capacitor-119EFF?style=flat-square&logo=capacitor&logoColor=white" alt="Capacitor" />
</p>

MyBoma helps Kenyan landlords, caretakers and letting agencies run their rentals from a phone. Landlords add buildings and units, invite tenants, invoice rent and utilities, and see who has paid at a glance, while rent goes straight to their own Paybill or bank account. It runs on the web and as Android and iOS apps.

<p align="center">
  <img src="assets/myboma-hero.webp" alt="MyBoma desktop home page: Manage your rentals" width="100%" />
</p>

<p align="center">
  <img src="assets/myboma-home.webp" alt="MyBoma mobile home page" width="19%" />
  <img src="assets/myboma-v2-dashboard.webp" alt="MyBoma landlord dashboard with rent collected, late rent, occupied units and open repairs" width="19%" />
  <img src="assets/myboma-v2-payments.webp" alt="MyBoma rent and payments view with received and unpaid totals" width="19%" />
  <img src="assets/myboma-v2-properties.webp" alt="MyBoma properties view with buildings and vacant units" width="19%" />
  <img src="assets/myboma-v2-tenants.webp" alt="MyBoma tenants list with deposits and remind and record payment actions" width="19%" />
</p>

<details>
<summary><b>✨ What I built</b></summary>

<br />

- **Billing engine:** rent, service charges, metered water and electricity, one-off charges and late fees on one itemised monthly invoice. Part payments clear the oldest arrears first, and overpayments carry forward.
- **Automatic M-Pesa Paybill matching:** each landlord registers their own confirmation URL with Safaricom. Payments are matched by account number, unit or phone, and anything ambiguous lands in a Paybill inbox to assign.
- **One receipt ledger:** STK Push, Paybill and imported statement rows are keyed by transaction code, so a payment reported twice is only applied once.
- **Agency tooling:** management fees, owner statements and payouts, arrears ageing and rent-roll reports with CSV exports.
- **One codebase, three platforms:** an installable PWA plus Android and iOS apps through Capacitor.
- **Security:** Better Auth sessions (email, Google and phone OTP), Zod validation on every route, rate-limited webhooks, and landlord Daraja keys encrypted at rest.

</details>

<details>
<summary><b>🏗️ Architecture overview</b></summary>

<br/>

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Segoe UI, sans-serif','fontSize':'15px','primaryColor':'#1f2233','primaryTextColor':'#e6e8f0','primaryBorderColor':'#3a3f5c','lineColor':'#6b7280','clusterBkg':'#16182400','clusterBorder':'#2a2e42','edgeLabelBackground':'#0d0f18'},'flowchart':{'curve':'basis','nodeSpacing':55,'rankSpacing':70,'padding':14}}}%%
flowchart LR
    APP["📱 &nbsp;React app<br/><i>Web · Android · iOS</i>"]
    TENANT["👤 &nbsp;Tenant pays<br/><b>Paybill</b>"]
    MPESA["💸 &nbsp;Safaricom Daraja"]
    BFF["⚙️ &nbsp;Express<br/><b>Web & mobile BFFs</b>"]
    LEDGER["🐘 &nbsp;Neon Postgres<br/><i>Receipt ledger</i>"]
    CRON["⏰ &nbsp;Daily cron"]
    R2["🗂️ &nbsp;Cloudflare R2<br/><i>Files</i>"]
    NOTIFY["✉️ &nbsp;Resend email + SMS"]

    APP ==> BFF
    TENANT ==> MPESA
    MPESA -- "C2B / STK callback" --> BFF
    BFF ==> LEDGER
    CRON -.-> BFF
    BFF --> R2
    BFF --> NOTIFY

    classDef client fill:#1a2332,stroke:#2f81f7,stroke-width:2px,color:#dbeafe,rx:12,ry:12;
    classDef rails fill:#1e2a1e,stroke:#4ade80,stroke-width:2px,color:#dcfce7,rx:12,ry:12;
    classDef core fill:#2a1e2e,stroke:#e0234e,stroke-width:2px,color:#fce7f3,rx:12,ry:12;
    classDef data fill:#1b2733,stroke:#38bdf8,stroke-width:2px,color:#e0f2fe,rx:12,ry:12;
    classDef svc fill:#241b33,stroke:#a855f7,stroke-width:2px,color:#f3e8ff,rx:12,ry:12;

    class APP,TENANT client;
    class MPESA rails;
    class BFF core;
    class LEDGER,R2 data;
    class CRON,NOTIFY svc;
```

</details>

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a id="venus"></a>

#### 🛰️ [Venus · Fleet management platform](https://venus.trackalways.cloud/live-map)

<p>
  <a href="https://venus.trackalways.cloud/live-map"><img src="https://img.shields.io/badge/Live-venus.trackalways.cloud-22C55E?style=flat-square" alt="Live at venus.trackalways.cloud" /></a>
  <img src="https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white" alt="NestJS" />
  <img src="https://img.shields.io/badge/PostGIS-336791?style=flat-square&logo=postgresql&logoColor=white" alt="PostGIS" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis" />
  <img src="https://img.shields.io/badge/Traccar_Cloud-1E88E5?style=flat-square" alt="Traccar Cloud" />
  <img src="https://img.shields.io/badge/Closed_source-6B7280?style=flat-square" alt="Closed source" />
</p>

Venus is the customer-facing brand of the Fleetpro fleet management platform: a real-time system for tracking and managing 600+ vehicles, devices and drivers. I lead the design and development of "Venus OS", its cross-platform UI, including the live map with geofencing and POIs, fleet KM analytics, fuel, video and driver hubs, and **Venus AI**, an integrated assistant that lets operators query vehicle statuses in natural language. *(Closed source, happy to walk through the architecture.)*

<p align="center">
  <img src="venus-livemap.png" alt="Venus live map tracking 600+ vehicles across Kenya" width="49%" />
  <img src="venus-dashboard.png" alt="Venus dashboard with fleet KM summary and mileage breakdown" width="49%" />
</p>

<details>
<summary><b>🏗️ Architecture overview</b></summary>

<br/>

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Segoe UI, sans-serif','fontSize':'15px','primaryColor':'#1f2233','primaryTextColor':'#e6e8f0','primaryBorderColor':'#3a3f5c','lineColor':'#6b7280','clusterBkg':'#16182400','clusterBorder':'#2a2e42','edgeLabelBackground':'#0d0f18'},'flowchart':{'curve':'basis','nodeSpacing':55,'rankSpacing':70,'padding':14}}}%%
flowchart LR
    GPS["🚗 &nbsp;GPS / Telematics<br/><b>600+ Units</b>"]
    TRACCAR["📡 &nbsp;Traccar Cloud<br/><i>Ingestion</i>"]
    API["⚙️ &nbsp;NestJS API<br/><b>Core Services</b>"]
    AI["🤖 &nbsp;Venus AI<br/><i>NL Query Engine</i>"]
    CACHE["⚡ &nbsp;Redis<br/><i>Cache</i>"]
    PG["🐘 &nbsp;PostgreSQL"]
    GIS["🗺️ &nbsp;PostGIS<br/><i>Geofences / POIs</i>"]
    WEB["🖥️ &nbsp;Venus OS<br/><b>Live Map + Analytics</b><br/>Fuel · Video · Driver Hubs"]

    GPS ==> TRACCAR ==> API
    API -.-> CACHE
    API --> PG
    API --> GIS
    API --> AI
    AI ==> WEB
    API ==> WEB

    classDef field fill:#1a2332,stroke:#2f81f7,stroke-width:2px,color:#dbeafe,rx:12,ry:12;
    classDef ingest fill:#1e2a1e,stroke:#4ade80,stroke-width:2px,color:#dcfce7,rx:12,ry:12;
    classDef core fill:#2a1e2e,stroke:#e0234e,stroke-width:2px,color:#fce7f3,rx:12,ry:12;
    classDef ai fill:#241b33,stroke:#a855f7,stroke-width:2px,color:#f3e8ff,rx:12,ry:12;
    classDef data fill:#1b2733,stroke:#38bdf8,stroke-width:2px,color:#e0f2fe,rx:12,ry:12;
    classDef client fill:#332a1a,stroke:#fbbf24,stroke-width:2px,color:#fef3c7,rx:12,ry:12;

    class GPS field;
    class TRACCAR ingest;
    class API,CACHE core;
    class AI ai;
    class PG,GIS data;
    class WEB client;
```

</details>

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a id="carpool"></a>

#### 🚕 [Carpool · Internal ride and fleet system](https://carpool.trackalways.cloud)

<p>
  <a href="https://carpool.trackalways.cloud"><img src="https://img.shields.io/badge/Live-carpool.trackalways.cloud-22C55E?style=flat-square" alt="Live at carpool.trackalways.cloud" /></a>
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white" alt="NestJS" />
  <img src="https://img.shields.io/badge/PostGIS-336791?style=flat-square&logo=postgresql&logoColor=white" alt="PostGIS" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis" />
  <img src="https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android" />
</p>

An Uber-style ride and fleet system for internal organisations: staff request transport, authorised teams approve requests and assign drivers and vehicles, and every trip is tracked live and kept for reporting. Built on a NestJS backend, PostgreSQL with PostGIS for spatial queries, Redis for caching and Traccar Cloud for telematics, with a Next.js web dashboard and an Android app.

<p align="center">
  <img src="assets/carpool-v2-overview.webp" alt="Carpool operations overview with pickups, approvals, transport queue, daily ride requests and fleet status" width="100%" />
</p>

<p align="center">
  <img src="assets/carpool-v2-mobile-overview.webp" alt="Carpool mobile overview with transport queue and fleet status" width="24%" />
  <img src="assets/carpool-v2-vehicles.webp" alt="Carpool mobile vehicles map with live fleet markers" width="24%" />
  <img src="assets/carpool-v2-reports.webp" alt="Carpool mobile reports and analytics" width="24%" />
  <img src="assets/carpool-v2-settings.webp" alt="Carpool mobile settings with alerts and Venus GPS integration" width="24%" />
</p>

<details>
<summary><b>✨ What I built</b></summary>

<br />

- **Multi-tenant dispatch platform** with role-based access for admins, managers, dispatchers and drivers, organisation-scoped data and admin impersonation.
- **Live vehicle tracking** that follows the road: server-sent events, OSRM map-matching and client-side interpolation for smooth, Uber-like movement.
- **Geospatial dispatch on PostGIS:** geofenced zones, compound-based availability and nearest-available-vehicle allocation with spatial KNN queries.
- **Telemetry pipeline** that cut position writes about 13× with a stationary-vehicle throttle, without losing tracking fidelity.
- **Responsive web and Android** from the same codebase via Capacitor.

</details>

<details>
<summary><b>🏗️ Architecture overview</b></summary>

<br/>

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Segoe UI, sans-serif','fontSize':'15px','primaryColor':'#1f2233','primaryTextColor':'#e6e8f0','primaryBorderColor':'#3a3f5c','lineColor':'#6b7280','clusterBkg':'#16182400','clusterBorder':'#2a2e42','edgeLabelBackground':'#0d0f18'},'flowchart':{'curve':'basis','nodeSpacing':60,'rankSpacing':70,'padding':14}}}%%
flowchart TB
    WEB["🖥️ &nbsp;Web Dashboard"]
    MOBILE["📱 &nbsp;Mobile App"]
    NEST["⚙️ &nbsp;NestJS API<br/><i>Monorepo</i>"]
    REDIS["⚡ &nbsp;Redis<br/><i>Caching</i>"]
    TRACCAR["📡 &nbsp;Traccar Cloud<br/><i>Telematics</i>"]
    RIDES["🚕 &nbsp;Ride Requests"]
    SPATIAL["🗺️ &nbsp;PostGIS<br/><i>Spatial Queries</i>"]

    WEB ==> NEST
    MOBILE ==> NEST
    NEST -.-> REDIS
    NEST ==> TRACCAR
    NEST --> RIDES
    NEST --> SPATIAL

    classDef client fill:#1a2332,stroke:#2f81f7,stroke-width:2px,color:#dbeafe,rx:12,ry:12;
    classDef core fill:#2a1e2e,stroke:#e0234e,stroke-width:2px,color:#fce7f3,rx:12,ry:12;
    classDef svc fill:#241b33,stroke:#a855f7,stroke-width:2px,color:#f3e8ff,rx:12,ry:12;
    classDef data fill:#1b2733,stroke:#38bdf8,stroke-width:2px,color:#e0f2fe,rx:12,ry:12;

    class WEB,MOBILE client;
    class NEST core;
    class REDIS,TRACCAR svc;
    class RIDES,SPATIAL data;
```

</details>

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a id="gregs-veld-safaris"></a>

#### 🦁 [Greg's Veld Safaris · Safari booking platform](https://www.gregsveldtafrica.org/)

<p>
  <a href="https://www.gregsveldtafrica.org/"><img src="https://img.shields.io/badge/Live-gregsveldtafrica.org-22C55E?style=flat-square" alt="Live at gregsveldtafrica.org" /></a>
</p>

A safari booking and travel platform built for Greg's Veld Safaris to help travellers, mostly from the UK, book safaris and vacations across Kenya. The system streamlines trip discovery and booking, showcasing curated safari packages and destinations with a polished, conversion-focused UI.

<p align="center">
  <img src="greg.png" alt="Greg's Veld Safaris booking platform homepage" width="49%" />
  <img src="greg1.png" alt="Greg's Veld Safaris safari packages and destinations" width="49%" />
</p>

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a id="more-projects"></a>

### 🗂️ More projects

<a id="trackalways-africa"></a>

#### [Trackalways Africa](https://trackalwaysafrica.com/)

Official web presence and digital branding for Trackalways Africa, designed and developed to showcase enterprise fleet telematics, fuel management and AI-driven tracking solutions across East Africa with a sleek, high-conversion UI and responsive performance.

<details>
<summary><b>🖼️ View screenshots</b></summary>

<p align="center">
  <img src="Screenshot 2026-07-29 150206.png" alt="Trackalways Africa website home page" width="49%" />
  <img src="Screenshot 2026-07-29 150309.png" alt="Trackalways Africa website solutions section" width="49%" />
</p>

</details>

<a id="kenya-science-leadership-programme"></a>

#### [Kenya Science Leadership Programme](https://www.kenyascienceleadershipprogram.co.ke/)

Web revamp and public-facing digital media assets for a national science leadership programme.

<details>
<summary><b>🖼️ View screenshots</b></summary>

<p align="center">
  <img src="Screenshot 2026-07-29 153756.png" alt="Kenya Science Leadership Programme website home page" width="49%" />
  <img src="Screenshot 2026-07-29 153851.png" alt="Kenya Science Leadership Programme website programme section" width="49%" />
</p>

</details>

#### [Cirqle Labs](https://cirqlelabs.vercel.app/)

A design studio and software venture landing page built with high-impact micro-interactions, responsive layout systems and modern UI engineering to showcase product design and full-stack development.

<details>
<summary><b>🖼️ View screenshots</b></summary>

<p align="center">
  <img src="Screenshot 2026-07-29 150519.png" alt="Cirqle Labs landing page hero" width="49%" />
  <img src="Screenshot 2026-07-29 150546.png" alt="Cirqle Labs landing page services section" width="49%" />
</p>

</details>

#### Zipp · Payments super app

A Kenyan payments super app concept with a bold yellow, black and deep-blue brand: send to Zipp users or M-Pesa, Paybill and Till, QR payments, bills, travel booking, and **Palm Pay** palm-vein biometric authentication as its core differentiator. Designed mobile-first with Kotlin and Jetpack Compose in mind.

<details>
<summary><b>🏗️ Architecture overview</b></summary>

<br/>

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Segoe UI, sans-serif','fontSize':'15px','primaryColor':'#1f2233','primaryTextColor':'#e6e8f0','primaryBorderColor':'#3a3f5c','lineColor':'#6b7280','clusterBkg':'#16182400','clusterBorder':'#2a2e42','edgeLabelBackground':'#0d0f18'},'flowchart':{'curve':'basis','nodeSpacing':55,'rankSpacing':70,'padding':14}}}%%
flowchart TB
    UI["📱 &nbsp;Compose UI<br/><i>Kotlin / Jetpack</i>"]
    PALM["🖐️ &nbsp;Palm Pay<br/><b>Palm-Vein Biometrics</b>"]
    WALLET["💳 &nbsp;Wallet / P2P"]
    QR["🔲 &nbsp;QR Payments"]
    BILLS["🧾 &nbsp;Bills & Travel"]
    MPESA["💸 &nbsp;M-Pesa<br/>Send · Paybill · Till"]

    UI --> WALLET
    PALM ==> WALLET
    UI --> QR
    UI --> BILLS
    WALLET ==> MPESA
    QR ==> MPESA
    BILLS ==> MPESA

    classDef app fill:#332f1a,stroke:#facc15,stroke-width:2px,color:#fef9c3,rx:12,ry:12;
    classDef bio fill:#241b33,stroke:#a855f7,stroke-width:2px,color:#f3e8ff,rx:12,ry:12;
    classDef core fill:#1a2332,stroke:#2f81f7,stroke-width:2px,color:#dbeafe,rx:12,ry:12;
    classDef rails fill:#1e2a1e,stroke:#4ade80,stroke-width:2px,color:#dcfce7,rx:12,ry:12;

    class UI app;
    class PALM bio;
    class WALLET,QR,BILLS core;
    class MPESA rails;
```

</details>

#### [Home Matchmaker](https://realestate-nu-gray.vercel.app/)

Full-stack student housing app with swipe-to-match discovery and automated in-app payments via the M-Pesa Daraja API (React, Node.js, Supabase).

#### [AfriFood](https://afrifood.vercel.app/)

Web and mobile recipe platform celebrating traditional African cuisine, database-driven with a custom relational schema in Supabase and heavily optimised image rendering.

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a id="tech-stack"></a>

### 🧰 Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=react,nextjs,ts,tailwind,figma,nodejs,nestjs,express,postgres,supabase,redis,kotlin,git,github&perline=14" alt="React, Next.js, TypeScript, Tailwind, Figma, Node.js, NestJS, Express, PostgreSQL, Supabase, Redis, Kotlin, Git, GitHub" />
</p>

<details>
<summary><b>See the full stack by category</b></summary>

<br />

| Category | Technologies |
| :--- | :--- |
| **Frontend & Design** | ![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB) ![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwindcss&logoColor=white) ![Figma](https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white) |
| **Backend & APIs** | ![Node.js](https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white) ![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white) |
| **Payments** | ![M-Pesa Daraja](https://img.shields.io/badge/M--Pesa_Daraja_API-4CAF50?style=for-the-badge&logo=safaricom&logoColor=white) ![Pesapal](https://img.shields.io/badge/Pesapal-1E3A8A?style=for-the-badge) ![Paystack](https://img.shields.io/badge/Paystack-00C3F7?style=for-the-badge&logo=paystack&logoColor=white) |
| **Databases & Caching** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white) ![PostGIS](https://img.shields.io/badge/PostGIS-336791?style=for-the-badge&logo=postgresql&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-1C1C1C?style=for-the-badge&logo=supabase&logoColor=00C485) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white) |
| **Mobile** | ![Kotlin](https://img.shields.io/badge/Kotlin-0095D5?style=for-the-badge&logo=kotlin&logoColor=white) ![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-4285F4?style=for-the-badge&logo=android&logoColor=white) ![Capacitor](https://img.shields.io/badge/Capacitor-119EFF?style=for-the-badge&logo=capacitor&logoColor=white) |
| **Maps & Telematics** | ![Mapbox](https://img.shields.io/badge/Mapbox-000000?style=for-the-badge&logo=mapbox&logoColor=white) ![Traccar](https://img.shields.io/badge/Traccar_Cloud-1E88E5?style=for-the-badge&logo=googlemaps&logoColor=white) |
| **Deployment & Tools** | ![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white) ![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white) |

</details>

---

<a id="about-me"></a>

### 👋 About me

- 🏀 Competitive basketball player when I'm away from the keyboard
- 🎓 BSc in Business Information Technology, Kabarak University
- 📜 Certified in Cisco Networking & Cybersecurity (CCNA) and IBM Data & AI Fundamentals
- 💬 Ask me about UI/UX systems, React state management, M-Pesa integrations, or Kotlin/Compose workflows

<p align="center">
  <a href="https://www.kelseysaul.dev/contact"><img src="https://img.shields.io/badge/Start_a_project-000000?style=for-the-badge&logo=minutemailer&logoColor=white" alt="Start a project" /></a>
</p>

<p align="right"><a href="#top">↑ Back to top</a></p>
