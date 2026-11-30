# Undergraduate Hub E-Sports

A competitive esports tournament management platform built for organizing, hosting, and managing university and community tournaments across **Free Fire**, **PUBG Mobile**, and **Chess**.

---

## Overview

**Undergraduate Hub E-Sports** streamlines end-to-end tournament operations—from team and solo player registration to payment verification, match room distribution, and live leaderboard updates. Designed with a clean, high-contrast administrative and player interface, the platform eliminates manual spreadsheet tracking and simplifies communication between tournament organizers and participants.

---

## Key Features

- **Multi-Game Tournament Support:** Create and manage Solo, Duo, and Squad tournaments for **Free Fire**, **PUBG Mobile**, and **Chess**.
- **Team & Player Registration:** Structured onboarding flow for players and squad captains with in-game ID (UID) and contact details.
- **bKash Payment Verification:** Built-in transaction ID submission and admin verification workflow for paid entry tournaments.
- **Automated Room ID & Password Distribution:** Securely release custom room credentials to verified participants prior to match start times.
- **Live Standings & Leaderboards:** Track match points, kill points, placement rankings, and tournament brackets in real time.
- **Admin Control Dashboard:** Manage active tournaments, approve/reject registrations, verify payments, and publish match results from a centralized panel.

---

## Tech Stack

- **Frontend:** Next.js, React, TypeScript, Tailwind CSS
- **Backend & Database:** Supabase (PostgreSQL, Authentication, Row-Level Security)
- **Notifications & Payments:** SwiftSMS Gateway, bKash Payment Verification
- **Deployment:** Vercel

---

## Getting Started

### Prerequisites

- Node.js `18.x` or higher
- npm, pnpm, or yarn
- A Supabase project instance

### Installation

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/Ashikurrahaman287/UNDERGRA-ESPORTS.git](https://github.com/Ashikurrahaman287/UNDERGRA-ESPORTS.git)
   cd UNDERGRA-ESPORTS

```

2. **Install dependencies:**
```bash
npm install

```


3. **Configure environment variables:**
Create a `.env.local` file in the root directory and add your configuration keys:
```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key
SWIFTSMS_API_KEY=your_swiftsms_api_key

```


4. **Run the development server:**
```bash
npm run dev

```


Open [http://localhost:3000](http://localhost:3000) in your browser to view the application.

---

## Deployment

The application is optimized for deployment on **Vercel**:

1. Push your code to GitHub (`main` branch).
2. Import the repository into [Vercel](https://vercel.com).
3. Add all required environment variables in the Vercel project settings.
4. Deploy to production.

---

## Contributing

Contributions, issues, and feature requests are welcome. Feel free to open a pull request or submit an issue in the repository.

---

## License

This project is proprietary to **Undergraduate Hub**. All rights reserved.

```

```
