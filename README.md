# Next Dashboard

A modern full-stack admin dashboard built with **Next.js 14**, **TypeScript**, and **Tailwind CSS**. Includes data visualization, calendar scheduling, form validation, and PostgreSQL integration.

## ✨ Features

- 📊 Interactive charts & analytics with **Recharts**
- 📅 Scheduling with **React Big Calendar** & **React Calendar**
- 📝 Type-safe forms with **React Hook Form + Zod**
- 🔐 Password hashing with **bcrypt**
- 🗄️ **PostgreSQL** integration via `pg`
- 🌐 API requests with **Axios**
- 🎨 Responsive UI with **Tailwind CSS**
- ✅ Fully **TypeScript**
- 🧹 Linting via **ESLint (next/core-web-vitals)**

## 🛠 Tech Stack

| Category     | Technology                                       |
| ------------ | ------------------------------------------------ |
| Framework    | Next.js 14.2.5 (App Router)                      |
| Language     | TypeScript 5                                     |
| UI           | React 18                                         |
| Styling      | Tailwind CSS 3.4                                 |
| Forms        | React Hook Form, Zod, @hookform/resolvers        |
| Database     | PostgreSQL (`pg`)                                |
| Auth         | bcrypt                                           |
| Charts       | Recharts                                         |
| Calendar     | React Big Calendar, React Calendar               |
| HTTP         | Axios                                            |
| Linting      | ESLint                                           |

## 📋 Prerequisites

- **Node.js** 18+
- **npm** (or pnpm/yarn)
- **PostgreSQL** 14+

## 🚀 Getting Started

### 1. Clone the repo

```bash
git clone https://github.com/<your-username>/next-dashboard.git
cd next-dashboard
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env.local` file in the project root:

```env
DATABASE_URL=postgresql://username:password@localhost:5432/next_dashboard
```

> Copy `.env.example` to `.env.local` and fill in your values.

### 4. Set up the database

```bash
createdb next_dashboard
```

If using the Prisma seed defined in `package.json`:

```bash
npx prisma db seed
```

### 5. Start the dev server

```bash
npm run dev
```

Open **http://localhost:3000** in your browser.

## 📜 Available Scripts

| Script          | Description                       |
| --------------- | --------------------------------- |
| `npm run dev`   | Start the development server      |
| `npm run build` | Build for production              |
| `npm start`     | Run the production build          |
| `npm run lint`  | Run ESLint                        |

## 📁 Project Structure

```
.
├── app/                 # Next.js App Router pages & layouts
├── components/          # Reusable UI components
├── lib/                 # DB client, helpers, utilities
├── prisma/              # Prisma schema & seed (if used)
├── public/              # Static assets
├── .env.example         # Sample environment variables
├── next.config.mjs
├── tailwind.config.ts
├── tsconfig.json
└── package.json
```

## 🔐 Environment Variables

| Variable       | Description                        |
| -------------- | ---------------------------------- |
| `DATABASE_URL` | PostgreSQL connection string       |
