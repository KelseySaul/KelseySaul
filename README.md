<a href="https://www.kelseysaul.dev/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/brand/banner-dark.png" />
    <img src="assets/brand/banner-light.png" alt="Kelsey Saul, product designer and full-stack developer" width="100%" />
  </picture>
</a>

I design and build products end to end, from Figma prototypes to production web and mobile apps. Most of my work is fleet tracking, fintech and payments software for East African businesses, built with React, Next.js, NestJS, PostgreSQL and Kotlin.

**[Portfolio](https://www.kelseysaul.dev/)** · **[LinkedIn](https://www.linkedin.com/in/kelsey-nakitare-72562b1a8/)** · **[Start a project](https://www.kelseysaul.dev/contact)**

## Selected work

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="#myboma"><img src="assets/brand/card-myboma.webp" alt="MyBoma" /></a>
      <br /><b>MyBoma</b>: rent, tenants and repairs for Kenyan landlords, paid by M-Pesa or bank.
    </td>
    <td width="50%" valign="top">
      <a href="#venus"><img src="assets/brand/card-venus.webp" alt="Venus" /></a>
      <br /><b>Venus</b>: live tracking and analytics for a fleet of 600+ vehicles.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <a href="#carpool"><img src="assets/brand/card-carpool.webp" alt="Carpool" /></a>
      <br /><b>Carpool</b>: ride requests, approvals and live dispatch for internal fleets.
    </td>
    <td valign="top">
      <a href="#sentinel"><img src="assets/brand/card-sentinel.webp" alt="Sentinel" /></a>
      <br /><b>Sentinel</b>: guard tracking, patrol verification and attendance for security firms.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <a href="#gregs-veld-safaris"><img src="assets/brand/card-gregs.webp" alt="Greg's Veld Safaris" /></a>
      <br /><b>Greg's Veld Safaris</b>: safari discovery and booking for UK travellers.
    </td>
    <td valign="top">
      <a href="#scils"><img src="assets/brand/card-scils.webp" alt="SCILS" /></a>
      <br /><b>SCILS</b>: memberships, ticketed events and payments for a science society.
    </td>
  </tr>
</table>

### Product demos

<table>
  <tr>
    <td width="56%" align="center" valign="middle">
      <img src="assets/brand/demo-gregs.webp" alt="Greg's Veld Safaris website on a laptop" width="100%" />
      <br /><sub>Greg's Veld Safaris, web</sub>
    </td>
    <td width="22%" align="center" valign="middle">
      <img src="assets/brand/demo-sentinel.webp" alt="Sentinel dashboard on a phone" width="100%" />
      <br /><sub>Sentinel, mobile</sub>
    </td>
    <td width="22%" align="center" valign="middle">
      <img src="assets/brand/demo-scils.webp" alt="SCILS website on a phone" width="100%" />
      <br /><sub>SCILS, mobile</sub>
    </td>
  </tr>
</table>

---

<a id="myboma"></a>

### [MyBoma](https://myboma.org) · Property management for Kenyan landlords

MyBoma helps Kenyan landlords, caretakers and letting agencies run their rentals from a phone. Landlords add buildings and units, invite tenants, invoice rent and utilities, and see who has paid at a glance, while rent goes straight to their own Paybill or bank account. It runs on the web and as Android and iOS apps.

**Stack:** React 19, Express, Neon Postgres, Drizzle, Better Auth, M-Pesa Daraja, Capacitor, Cloudflare R2

<p align="center">
  <img src="assets/myboma-home.webp" alt="MyBoma mobile home page" width="19%" />
  <img src="assets/myboma-v2-dashboard.webp" alt="MyBoma landlord dashboard" width="19%" />
  <img src="assets/myboma-v2-payments.webp" alt="MyBoma rent and payments view" width="19%" />
  <img src="assets/myboma-v2-properties.webp" alt="MyBoma properties view" width="19%" />
  <img src="assets/myboma-v2-tenants.webp" alt="MyBoma tenants list" width="19%" />
</p>

<details>
<summary><b>Highlights</b></summary>

<br />

- A billing engine that puts rent, service charges, metered utilities, one-off charges and late fees on one itemised monthly invoice. Part payments clear the oldest arrears first, and overpayments carry forward.
- Automatic M-Pesa Paybill matching. Each landlord registers their own confirmation URL with Safaricom, payments are matched by account number, unit or phone, and anything ambiguous goes to an inbox to assign.
- STK Push, Paybill and imported statements share one receipt ledger keyed by transaction code, so a payment reported twice is only applied once.
- Agency tooling: management fees, owner statements and payouts, arrears ageing and rent-roll reports.
- One React codebase shipped as a PWA and as Android and iOS apps.

</details>

<details>
<summary><b>Architecture</b></summary>

```mermaid
flowchart LR
    APP["React app<br/>web, Android, iOS"] --> BFF["Express<br/>web and mobile BFFs"]
    TENANT["Tenant pays Paybill"] --> MPESA["Safaricom Daraja"]
    MPESA -- "C2B / STK callback" --> BFF
    BFF --> LEDGER[("Neon Postgres<br/>receipt ledger")]
    CRON["Daily cron"] --> BFF
    BFF --> R2["Cloudflare R2"]
    BFF --> NOTIFY["Email and SMS"]
```

</details>

<a id="venus"></a>

### [Venus](https://venus.trackalways.cloud/live-map) · Fleet management platform

Venus is the customer-facing brand of the Fleetpro fleet management platform, a real-time system for tracking and managing 600+ vehicles, devices and drivers. I lead the design and development of its cross-platform UI: the live map with geofencing and POIs, fleet mileage analytics, fuel, video and driver hubs, and Venus AI, an assistant that lets operators query vehicle status in plain language. The code is closed source; I'm happy to walk through the architecture.

**Stack:** NestJS, PostgreSQL, PostGIS, Redis, Traccar Cloud, React

<details>
<summary><b>Screens</b></summary>

<p align="center">
  <img src="venus-livemap.png" alt="Venus live map tracking vehicles across Kenya" width="49%" />
  <img src="venus-dashboard.png" alt="Venus fleet mileage dashboard" width="49%" />
</p>

</details>

<details>
<summary><b>Architecture</b></summary>

```mermaid
flowchart LR
    GPS["GPS units<br/>600+ vehicles"] --> TRACCAR["Traccar Cloud<br/>ingestion"]
    TRACCAR --> API["NestJS API"]
    API -.-> CACHE["Redis cache"]
    API --> PG[("PostgreSQL")]
    API --> GIS[("PostGIS<br/>geofences, POIs")]
    API --> AI["Venus AI<br/>natural-language queries"]
    API --> WEB["Venus OS<br/>live map and analytics"]
    AI --> WEB
```

</details>

<a id="carpool"></a>

### [Carpool](https://carpool.trackalways.cloud) · Internal ride and fleet system

A ride and fleet system for organisations that run their own vehicles. Staff request transport, authorised teams approve requests and assign drivers and vehicles, and every trip is tracked live and kept for reporting. I built the backend, the web dashboard and the Android app.

**Stack:** Next.js, NestJS, PostgreSQL, PostGIS, Redis, Server-Sent Events, OSRM, Traccar Cloud, Capacitor

<p align="center">
  <img src="assets/carpool-v2-mobile-overview.webp" alt="Carpool mobile overview" width="24%" />
  <img src="assets/carpool-v2-vehicles.webp" alt="Carpool vehicles map" width="24%" />
  <img src="assets/carpool-v2-reports.webp" alt="Carpool reports" width="24%" />
  <img src="assets/carpool-v2-settings.webp" alt="Carpool settings" width="24%" />
</p>

<details>
<summary><b>Highlights</b></summary>

<br />

- Multi-tenant dispatch with role-based access for admins, managers, dispatchers and drivers, organisation-scoped data and admin impersonation.
- Live tracking that follows the road, using server-sent events, OSRM map-matching and client-side interpolation.
- Geospatial dispatch on PostGIS: geofenced zones and nearest-available-vehicle allocation with spatial KNN queries.
- A stationary-vehicle throttle that cut position writes about 13× without losing tracking fidelity.

</details>

<details>
<summary><b>Architecture</b></summary>

```mermaid
flowchart TB
    WEB["Web dashboard"] --> NEST["NestJS API"]
    MOBILE["Android app"] --> NEST
    NEST -.-> REDIS["Redis cache"]
    NEST --> TRACCAR["Traccar Cloud<br/>telematics"]
    NEST --> RIDES[("Ride requests")]
    NEST --> SPATIAL[("PostGIS<br/>spatial queries")]
```

</details>

<a id="sentinel"></a>

### [Sentinel](https://sentinel.trackalways.cloud/) · Guard management SaaS

Sentinel gives security companies one platform for their guards, sites and clients. Each company's data is isolated in the database itself, guards are tracked and verified on patrol in real time, and live clock events feed an attendance engine that payroll can rely on.

**Stack:** React, Express, PostgreSQL, Prisma, Redis and BullMQ, React Native, Leaflet, Turborepo

<details>
<summary><b>Highlights</b></summary>

<br />

- Tenant isolation enforced by PostgreSQL row-level security, with role-based access across six account types.
- Real-time guard tracking and patrol verification with GPS geofencing, plus an offline-first mobile client that syncs safely on poor connections.
- An attendance engine that computes rostered versus actual hours from live clock events, with timesheet exports and an API for payroll.
- Iterative security audits covering tenant isolation, session revocation and credential exposure, backed by CI, automated tests and database backups.

</details>

<a id="gregs-veld-safaris"></a>

### [Greg's Veld Safaris](https://www.gregsveldtafrica.org/) · Safari booking platform

A booking and travel platform for Greg's Veld Safaris that helps travellers, mostly from the UK, find and book safaris and holidays across Kenya, with curated packages and destinations and a conversion-focused booking flow.

<details>
<summary><b>Screens</b></summary>

<p align="center">
  <img src="greg.png" alt="Greg's Veld Safaris home page" width="49%" />
  <img src="greg1.png" alt="Greg's Veld Safaris packages and destinations" width="49%" />
</p>

</details>

<a id="scils"></a>

### [SCILS](https://scils.co.ke) · Membership, events and payments platform

SCILS grew out of the Kenya Science Leadership Programme, which I had previously built a website for. When the programme became a society, I rebuilt the site into a platform that runs the organisation: researchers apply for and renew memberships, buy event tickets, donate and verify certificates, while staff manage members, events, check-in, campaigns and payments.

**Stack:** Next.js 16, React 19, PHP 8.1, Neon Postgres, Cloudflare R2, Pesapal, M-Pesa Daraja

<details>
<summary><b>Highlights</b></summary>

<br />

- Paid memberships across five categories, with renewals, reminder emails and certificates anyone can verify on a public page.
- Event ticketing with guest and member tiers, Pesapal and M-Pesa checkout, emailed QR tickets and phone-camera check-in. Load-tested with 40 parallel connections: 150 buyers for 100 places sold exactly 100.
- Payments, memberships, registrations, donations and newsletters modelled as state machines, each defined in one place.
- An admin dashboard with owner and staff roles, an audit log and newsletter campaigns.

</details>

---

## Other projects

| Project | What it is |
| :--- | :--- |
| [Trackalways Africa](https://trackalwaysafrica.com/) | Company website for a fleet telematics and fuel management provider. |
| [Kenya Science Leadership Programme](https://www.kenyascienceleadershipprogram.co.ke/) | Website and digital media for a national programme, later rebuilt as SCILS. |
| [Cirqle Labs](https://cirqlelabs.vercel.app/) | Landing page for a design studio and software venture. |
| [Zipp](https://github.com/KelseySaul/zipp) | Kenyan payments super app with palm-vein biometric authentication. Native Android in Kotlin and Jetpack Compose. |
| [Home Matchmaker](https://realestate-nu-gray.vercel.app/) | Student housing app with swipe-to-match discovery and M-Pesa payments. |
| [AfriFood](https://afrifood.vercel.app/) | Recipe platform for traditional African cuisine, built on Supabase. |

## Tools

| | |
| :--- | :--- |
| **Design and frontend** | Figma, React, Next.js, TypeScript, Tailwind CSS |
| **Backend** | Node.js, NestJS, Express, PHP |
| **Data** | PostgreSQL, PostGIS, Redis, Supabase, Neon |
| **Mobile** | Kotlin, Jetpack Compose, Capacitor, React Native |
| **Payments** | M-Pesa Daraja, Pesapal, Paystack |
| **Maps and telematics** | Mapbox, Leaflet, Traccar, OSRM |
| **Infrastructure** | Cloudflare, Vercel, Linux VPS, Git |

## About

BSc in Business Information Technology from Kabarak University, with certifications in Cisco Networking and Cybersecurity (CCNA) and IBM Data and AI Fundamentals. Away from the keyboard I play competitive basketball.

I'm happy to talk about UI and UX systems, M-Pesa integrations, fleet tracking or Kotlin and Compose. The quickest way to reach me is through [kelseysaul.dev](https://www.kelseysaul.dev/contact).
