<p align="center">
  <img src="public/images/re-logo.jpg" alt="RE Sport Hub Official Logo" width="120" />
</p>

<h1 align="center">RE Sport Hub × Health OS</h1>
<p align="center">
  <strong>Egypt's Complete Athlete Ecosystem, Sport Luxury Gym, Rehab Clinic, Recovery Centre & Tele-Queueing OS — Nasr City, Cairo</strong>
</p>

<p align="center">
  <a href="https://resport-hub-website.vercel.app"><strong>🌐 Live Website</strong></a> &nbsp;•&nbsp;
  <a href="https://resport-hub-website.vercel.app/docs/resport-hub-demo.webm"><strong>🎬 Watch HD Demo Video</strong></a> &nbsp;•&nbsp;
  <a href="https://resport-hub-website.vercel.app/portal"><strong>❤️ Health OS Portal</strong></a> &nbsp;•&nbsp;
  <a href="https://resport-hub-website.vercel.app/login"><strong>🏋️ Athlete Login</strong></a> &nbsp;•&nbsp;
  <a href="https://resport-hub-website.vercel.app/admin"><strong>🛡️ Admin Console</strong></a>
</p>

## Live Demo Video & Preview

> **🎬 Watch Full HD Walkthrough (1280×720):** [Play `resport-hub-demo.webm` Online](https://resport-hub-website.vercel.app/docs/resport-hub-demo.webm) · [Download Video File](public/docs/resport-hub-demo.webm)

<p align="center">
  <a href="https://resport-hub-website.vercel.app/docs/resport-hub-demo.webm">
    <img src="public/docs/demo-showcase.png" alt="Click to Watch RE Sport Hub HD Demo Video" width="100%" />
  </a>
</p>

---

## Feature Overview Posters (English & Arabic)

### English Feature Guide
<p align="center">
  <img src="public/docs/RE-Sport-Hub-Features-EN.png" alt="RE Sport Hub Features — English" width="100%" />
</p>

### الدليل العربي الكامل للمميزات (Arabic RTL)
<p align="center">
  <img src="public/docs/RE-Sport-Hub-Features-AR.png" alt="RE Sport Hub Features — Arabic" width="100%" />
</p>

---

## Live Demo Screenshots

| Home & 4 RE Divisions (`/`) | Health OS Athlete Portal (`/portal`) |
| :---: | :---: |
| ![Home](public/docs/01-home-en.png) | ![Health OS](public/docs/03-health-os-portal.png) |

| Divisions & Weekly Timetable (`/programs`) | Athlete Login & Court Profile (`/login`) |
| :---: | :---: |
| ![Programs](public/docs/02-programs-divisions.png) | ![Athlete Login](public/docs/04-athlete-login.png) |

---

## Core Architecture & Features

### 1. Authentic RE Sport Hub Brand & 4 RE Divisions
- **REstrength:** Sport Luxury Gym, Keiser racks, Rogue plyo zone & floodlit outdoor agility turf.
- **REhab Clinic:** Sports physiotherapy, ACL Reconstruction return-to-sport protocols, **Tecar, Magnetic, Laser, Shockwave & Aquatic Fitness**, plus Force-Plate biomechanics diagnostics.
- **REcover Centre:** Indoor Hydrotherapy Pool, Aqua Board stability, **Cryotherapy, Digital Ice / Hot Contrast Baths, Ice / Air Compression, Jacuzzi, Sauna, Steam & Sports Massage**.
- **REshape Clinic:** Clinical sports nutrition + interactive **Athlete BMI & Daily Fuel Calculator**.
- **Real Media & Branding:** Official RE Sport Hub logo, custom site icon/favicon (`icon.png`, `apple-icon.png`, `favicon.png`), real high-resolution Nasr City photography, and full **English / Arabic (RTL)** toggle.

### 2. Health Hub Clinic OS Portal (`/portal`)
- **Instant Role Switcher:** Switch between **Athlete / Patient View**, **Doctor / Specialist View**, and **Admin Console (`/admin`)**.
- **Athlete Care Dashboard:**
  - Live Waiting-Room Queue Card (token `#N`, serving status, estimated wait time, 1-click Check-In).
  - **3D Interactive Digital Health Card** with cursor 3D tilt, deterministic **21×21 QR Code SVG**, Blood Type, Allergies, Emergency Contact & custom avatar upload.
  - **Animated BMI Health Meter** (`14–36` gauge pin + Healthy Weight Target Range).
  - **Health & Recovery Progress Timeline:** Interactive SVG chart tracking Weight, Pain Score (`0–10`), Blood Pressure & Notes.
  - **6-Step Clinical Booking & Checkout Wizard:** GPS Haversine branch distance, specialist cards, live conflict-free time slots, Full / 25% Deposit checkout across **InstaPay, Vodafone Cash, Fawry & Visa**, and **Printable / WhatsApp Receipts**.
- **Doctor / Specialist Workspace:**
  - Doctor KPIs, completion progress bar, Next Upcoming Athlete Spotlight, **Complete & Write Clinical Report Modal** (Diagnosis, Prescription, Follow-Up Date, Private Notes, Auto-Deduct 1 Session Package), Weekly Availability & Fee editor.
- **Live Tele-Queueing + Fullscreen Lobby TV Mode + 14-Day Recall Radar:**
  - Call Next Athlete, Room labels, WhatsApp Turn alerts, **Fullscreen Lobby TV Mode** (`NOW SERVING` / `UP NEXT IN QUEUE` + live clock), and **Follow-Up Recall Radar** with 1-click WhatsApp reminders.

### 3. Athlete Accounts & Cloud Sync (`/login`)
- Clean **Email & Phone Number** Sign In and Create Account backed by **Supabase Cloud Postgres** (`supabase/schema.sql`).
- Captures **Sport** (with dynamic sport-specific **Court Position** + **"Other — Write Your Sport"** custom input), **Weight (kg)**, **Height (cm)**, and live **BMI**.
- Auto-fills reservations in the Booking Modal and syncs directly to the Admin **Registered Athletes** tab.

### 4. Host & Primary Admin Command Center (`/admin`)
- Protected by your Primary Admin Passcode (defaults to `RESPORT2026`, customizable in `/admin` or via `NEXT_PUBLIC_ADMIN_PASSWORD` in Vercel).
- **13 Integrated Admin Modules:** Bookings Inbox (with ID Card Viewer), Registered Athletes (with ID Card Viewer), **AI Plans & Doctor Check**, Live Queue & TV, Clinical Appointments, Session Packages, Payments & Revenue Charts (with styled **Excel `.xls` Export**), Branches & Customer Service, Admin Approvals & Multi-Theme Branding, Site & Contact CMS, Official Pricing CMS, Divisions & Services, and Host & Security.

### 5. Built-In RE AI Coach, Official Pricing & ID Card Verification
- **Official Civilian / Armed Forces / Police Pricing (`/plans`):** Exact Gym (Single Session, 1M, 3M, 6M, 1Y), REcover Spa, and REhab Assessment/Sessions/Packages rates with built-in Police per-session calculator.
- **ID Upload & Live Camera Verification:** Armed Forces & Police members upload or snap their official ID card — and family members (**Son, Daughter, Wife**) upload or snap their **Clubs & Hotels ID** — verified by Admin inside `/admin`.
- **Built-In RE AI Coach & Doctor-Verified Plans (`/portal?tab=ai_plans`):**
  - Site-wide bilingual **RE AI Helper** chat widget answering pricing, ID rules, doctors, and booking questions.
  - **Extra AI Subscription Add-On** (`+600 Civilian` / `+450 Armed Forces` / `+350 Police` EGP/mo) unlocked after a base membership to generate personalized **Gym (`REstrength`)**, **Nutrition (`REshape`)**, and **Recovery (`REcover`)** plans.
  - **Mandatory Clinical Review:** Every AI-generated plan is routed directly to logged-in doctors (**Dr. Zosta Basha** & **Dr. Amr Yuri**) to inspect, add clinical overrides, and approve or request revision.

### 6. Pitch & Video Playbook
- Includes [`PITCH_AND_VIDEO_SCRIPT.md`](PITCH_AND_VIDEO_SCRIPT.md) and [`demo-assets/`](demo-assets/) (inspired by the Asili Redesign presentation pack) with a 60-second demo video script, Instagram DM template, and cold email pitch.

---

## Tech Stack
- **Next.js 15** (App Router) • **React 19** • **TypeScript**
- **Tailwind CSS v4** • **Lucide React**
- **Supabase** (`@supabase/supabase-js`) • **PWA Manifest** (`public/manifest.json`)

## Live Deployment (Vercel)

- **Main Website:** [https://resport-hub-website.vercel.app](https://resport-hub-website.vercel.app)
- **Health OS Portal (Athlete & Doctor):** [https://resport-hub-website.vercel.app/portal](https://resport-hub-website.vercel.app/portal)
- **Athlete Login & Sign Up:** [https://resport-hub-website.vercel.app/login](https://resport-hub-website.vercel.app/login)
- **Primary Admin Command Center:** [https://resport-hub-website.vercel.app/admin](https://resport-hub-website.vercel.app/admin)

## Cloud Database Setup (Supabase + Vercel)
1. Create a free project at [supabase.com](https://supabase.com) and run [`supabase/schema.sql`](supabase/schema.sql) in the **SQL Editor**.
2. In **Authentication → Sign In / Providers → Email**, disable *Confirm email* for instant onboarding.
3. Add `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, and optionally `NEXT_PUBLIC_ADMIN_PASSWORD` in **Vercel → Settings → Environment Variables**, then redeploy.
