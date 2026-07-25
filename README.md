# 📰 My Press

## News Publishing Web Application (Frontend)

An enterprise-grade, modern, full-stack **News & Press Publishing Web Platform** built with **Next.js 16 (App Router)**, **TypeScript**, **Tailwind CSS**, and **Shadcn UI**. Featuring role-based access control (RBAC), Server Actions, JWT authentication, gated premium news content, and dedicated dashboards for Authors and Admins.

---

## 🌟 Key Features

### 🔓 Authentication & Security

- **JWT-Based Authentication**: Secure authentication flow with HttpOnly cookies.
- **Token Management**: Automatic token refresh mechanism and server-side session checks (`getMe`).
- **Server Actions**: Direct server-side mutation handling for login, registration, and logout.

### 📰 Public News Portal

- **Dynamic News Feed**: Browsable public articles with keyword and category search.
- **Detailed Article View**: Rich dynamic news pages (`/news/[id]`).
- **Responsive Layout**: Public navigation bar, responsive mobile menu, and clean footer.

### 💎 Premium Content & Subscriptions

- **Paywall / Gated Articles**: Restricted premium news section (`/premium`) accessible only to active subscribers.
- **Subscription Checkout**: Intuitive pricing tiers and subscription flow (`/payment`).
- **Real-Time Access Check**: Server-side subscription status validation before serving premium content.

### 📊 Role-Based Dashboards (RBAC)

- **Author Dashboard**:
  - View published posts and performance summary.
  - Create, Edit, and Delete news articles (`/dashboard/my-posts`) using modal dialogs (`PostFormDialog`).
- **Admin Dashboard**:
  - Centralized admin overview and system-wide management tools.
- **Dynamic Sidebar Navigation**: Automatically adjusts sidebar items based on user roles (`ADMIN` vs `AUTHOR` vs `USER`).

### 🎨 UI & UX Highlights

- **Shadcn UI & Radix Primitives**: Polished, accessible UI components (Dialogs, Sheets, Badges, Cards, Tooltips).
- **Toast Notifications**: Built-in interactive notifications powered by `Sonner`.
- **Skeleton Loaders**: Zero-layout-shift experience during data fetching.

---

## 🛠️ Tech Stack

| Category            | Technology                                                                 |
| :------------------ | :------------------------------------------------------------------------- |
| **Framework**       | [Next.js 16 (App Router)](https://nextjs.org/)                             |
| **Language**        | [TypeScript](https://www.typescriptlang.org/)                              |
| **Styling**         | [Tailwind CSS](https://tailwindcss.com/)                                   |
| **UI Components**   | [Shadcn UI](https://ui.shadcn.com/), [Radix UI](https://www.radix-ui.com/) |
| **Icons**           | [Lucide React](https://lucide.dev/)                                        |
| **Authentication**  | JSON Web Tokens (`jsonwebtoken`), HttpOnly Cookies                         |
| **Notifications**   | [Sonner](https://sonner.emilkowal.ski/)                                    |
| **Package Manager** | `pnpm`                                                                     |

---

## 📁 Project Directory Structure

```text
project-nextjs-press-frontend/
├── app/
│   ├── (authGroup)/             # Authentication Routes (Login, Register)
│   │   ├── _actions/            # Server Actions for Auth (login, register)
│   │   ├── _components/         # Auth Forms (LoginForm)
│   │   ├── login/               # /login page
│   │   └── register/            # /register page
│   │
│   ├── (publicGroup)/           # Public Portal Routes
│   │   ├── _actions/            # Public Server Actions (getPremiumNews, subscribe)
│   │   ├── _components/         # News Cards, Search Bars, Pricing Sections
│   │   ├── news/                # /news & /news/[id] pages
│   │   ├── payment/             # /payment page
│   │   ├── premium/             # /premium paywalled news page
│   │   └── page.tsx             # Home Page
│   │
│   ├── (dashboardGroup)/        # Role-Based Dashboard Routes
│   │   ├── _actions/            # Dashboard Actions (CRUD for Posts)
│   │   ├── _components/         # Dashboard Sidebar, Post Modals, Cards
│   │   ├── _config/             # Navigation config for Admin & Author
│   │   ├── admin-dashboard/     # Admin Dashboard Home
│   │   ├── author-dashboard/    # Author Dashboard Home
│   │   └── dashboard/           # User/Author Management (my-posts, profile)
│   │
│   ├── globals.css              # Global CSS & Tailwind styles
│   ├── layout.tsx               # Root Layout with Sonner Provider
│   ├── error.tsx                # Global Error Fallback
│   └── loading.tsx              # Global Loading Skeleton
│
├── components/
│   ├── shared/                  # Navbar, Footer, Common components
│   └── ui/                      # Shadcn UI primitives (Button, Dialog, Sheet, etc.)
│
├── hooks/                       # Custom React hooks (e.g., use-mobile)
├── lib/                         # Utilities & TypeScript interfaces (`types.ts`)
├── service/                     # API Services (`getMe.ts`, `refreshToken.ts`, `logout.ts`)
├── utils/                       # Utility functions (`jwt.ts`, `utils.ts`)
└── proxy.ts                     # API Request Proxy configuration

```

### 🔑 Available Scripts

In the project directory, you can run:

```
pnpm dev - Starts the development server with Hot Module Replacement (HMR).
```

```
pnpm build - Builds the application for production deployment.
```

```
pnpm start - Starts the production server after building.
```

```
pnpm lint - Runs ESLint to check for code quality and style issues.

```
