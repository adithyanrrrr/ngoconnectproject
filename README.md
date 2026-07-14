# NGOConnect

A modern, production-ready NGO & Charity Management System built with Next.js 14, TypeScript, Tailwind CSS, and Supabase.

## Features

- 🔐 **Authentication** - Login, Registration, Forgot Password with Role-Based Access Control
- 📊 **Dashboard** - KPI Cards, Interactive Charts, Notifications, Real-time Overview
- ❤️ **Donor Management** - CRUD operations, Search, Filter, Pagination, Donation History
- 👥 **Volunteer Management** - Registration, Skills, Task Assignment, Working Hours
- 📢 **Campaign Management** - Create Campaigns, Progress Tracking, Beneficiary Linkage
- 🤝 **Beneficiary Management** - Registration, Campaign Assignment, Distribution History
- 📦 **Inventory Management** - Items, Categories, Low Stock Alerts, Distribution Records
- 💰 **Finance Module** - Income/Expenses, Fund Utilization, PDF Receipt Generation
- 📈 **Reports & Analytics** - Charts, Trends, Export to PDF/Excel/CSV
- ⚙️ **Settings** - Profile, Theme (Dark/Light), Notifications, Password Change

## Tech Stack

- **Framework**: Next.js 14 (App Router)
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **Database**: Supabase (PostgreSQL)
- **Auth**: Supabase Auth
- **Forms**: React Hook Form + Zod
- **Charts**: Recharts
- **Icons**: Lucide React
- **PDF**: jsPDF
- **Animations**: Framer Motion

## Getting Started

### Prerequisites

- Node.js 18+
- Supabase account

### Setup

1. Clone the repository
2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a Supabase project at https://supabase.com

4. Run the database schema:
   - Go to Supabase SQL Editor
   - Copy and paste `supabase/schema.sql`
   - Execute

5. Configure environment variables:
   - Update `.env.local` with your Supabase credentials:
   ```
   NEXT_PUBLIC_SUPABASE_URL=your_project_url
   NEXT_PUBLIC_SUPABASE_ANON_KEY=your_anon_key
   ```

6. Run the development server:
   ```bash
   npm run dev
   ```

7. Open http://localhost:3000

## Project Structure

```
src/
├── app/                    # Next.js App Router pages
│   ├── (auth)/            # Authentication pages
│   ├── (dashboard)/       # Dashboard pages (all modules)
│   └── api/               # API routes
├── components/            # React components
│   ├── dashboard/         # Dashboard-specific components
│   ├── landing/           # Landing page sections
│   └── ui/                # Reusable UI components
├── lib/                   # Utilities and configurations
│   ├── supabase/          # Supabase clients
│   ├── validations/       # Zod schemas
│   └── utils/             # Helper functions
├── providers/             # React context providers
└── types/                 # TypeScript type definitions
```

## Deployment

Build for production:
```bash
npm run build
npm start
```

Deploy to Vercel:
```bash
npx vercel
```

## License

MIT
