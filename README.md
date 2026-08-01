<div align="center">

# 🩸 BloodGrid — Frontend

**A full-stack blood donation platform with tri-level RBAC, PDF report generation, and content moderation**

[![React](https://img.shields.io/badge/React_19-61DAFB?logo=react)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite_7-646CFF?logo=vite)](https://vitejs.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_v4-06B6D4?logo=tailwindcss)](https://tailwindcss.com/)
[![Firebase](https://img.shields.io/badge/Firebase_Auth-FFCA28?logo=firebase)](https://firebase.google.com/)
[![TanStack Query](https://img.shields.io/badge/TanStack_Query_v5-FF4154?logo=reactquery)](https://tanstack.com/query/latest)
[![Live Demo](https://img.shields.io/badge/Live-bloodgrid--bd.web.app-DC2626?logo=firebase)](https://bloodgrid-bd.web.app/)

</div>

---

## 📋 Overview

BloodGrid is a full-stack blood donation platform that connects donors, volunteers, and administrators through a unified request-management system. The frontend is a **React 19 + Vite** SPA built with **Tailwind CSS v4** and **DaisyUI**, featuring a **five-layer route guarding system** (Private, Admin, Volunteer, Admin+Volunteer, Donor), **JWT-secured Axios interceptors** with automatic logout on token expiry, **PDF report generation** for donation records, a **rich-text blog editor** with draft/published moderation, and **real-time role resolution** via TanStack Query.

> 🔗 **Live:** [https://bloodgrid-bd.web.app](https://bloodgrid-bd.web.app)  
> 🔗 **Backend Repo:** [bloodgrid-server](https://github.com/ishtiakalhumaidi/bloodgrid-server)

---

## ✨ Key Features

| Feature | Description |
|---------|-------------|
| **🛡️ Five-Layer Route Guarding System** | `PrivateRoute` (any authenticated), `AdminRoute`, `VolunteerRoute`, `AdminVolunteerRoute` (union access), and `DonorRoute` — each validates Firebase auth state AND backend role with loading skeletons |
| **🔐 Axios Secure with JWT Interceptors** | Custom `useAxiosSecure` hook creates an Axios instance with request interceptor injecting `Bearer` tokens and response interceptor handling 401 (auto-logout → login redirect) and 403 (forbidden page redirect) |
| **🎭 Real-Time Role Resolution** | `useRole` hook uses TanStack Query to fetch the user's role from the backend (`/user-role?email=`), cached by email with `enabled` flag to prevent unnecessary requests |
| **📄 PDF Report Generation** | `@react-pdf/renderer` generates downloadable PDF reports of donation request search results with formatted tables, headers, and metadata — rendered client-side without server round-trips |
| **📝 Jodit Rich Text Blog Editor** | WYSIWYG editor for blog content creation with HTML output, used in the blog creation flow with draft status by default |
| **🩸 Blood Donor Search & Discovery** | Public-facing donor directory with blood group filtering, district-based search, and availability status — enabling emergency blood seekers to find nearby donors |
| **📊 Donation Request Lifecycle** | Full CRUD for blood donation requests with four-state status machine: `pending` → `inprogress` → `done` / `canceled` — each role has different mutation permissions |
| **📰 Blog Content Governance** | Draft/published workflow where any user can create drafts, but only Admins can publish/unpublish or delete — public feed shows only published content with DOMPurify XSS sanitization |
| **🌗 DaisyUI Theme System** | Dark/light mode toggle with `localStorage` persistence and DaisyUI's built-in theme classes across all 30+ UI components |
| **🎬 AOS + Framer Motion Animation Stack** | AOS for scroll-triggered entrance animations on the landing page, Framer Motion for component transitions and micro-interactions |
| **🖼️ ImgBB Image Upload Pipeline** | Direct image upload to ImgBB API for blog covers and user avatars, with URL storage in MongoDB |
| **💳 Stripe Integration (Future-Ready)** | Stripe React SDK pre-installed for a planned donation-based funding system — checkout components and provider setup in place |
| **🍞 SweetAlert2 Toast Notifications** | Non-blocking, position-aware toast feedback for all async CRUD operations across donation requests, blogs, and user management |
| **📅 date-fns Date Formatting** | Human-readable relative dates and formatted timestamps across the donation request timeline and blog publish dates |

---

## 🛠️ Tech Stack

**Core**
- [React 19](https://react.dev/) — UI library with concurrent features
- [Vite](https://vitejs.dev/) — Build tool & dev server
- [React Router v7](https://reactrouter.com/) — Client-side routing

**Styling & UI**
- [Tailwind CSS v4](https://tailwindcss.com/) — Utility-first CSS
- [DaisyUI](https://daisyui.com/) — Component-class plugin for Tailwind

**Authentication**
- [Firebase Auth](https://firebase.google.com/docs/auth) — Email/password + Google OAuth

**State & Data**
- [TanStack React Query v5](https://tanstack.com/query/latest) — Server-state synchronization, caching, background refetching
- [React Hook Form](https://react-hook-form.com/) — Performant form state management

**Content & Media**
- [Jodit React](https://xdsoft.net/jodit/) — Rich text WYSIWYG editor
- [DOMPurify](https://github.com/cure53/DOMPurify) — XSS sanitization for rendered HTML
- [ImgBB API](https://api.imgbb.com/) — Image hosting for blog covers and avatars

**PDF Generation**
- [@react-pdf/renderer](https://react-pdf.org/) — Client-side PDF document generation

**Animation**
- [AOS](https://michalsnik.github.io/aos/) — Scroll-triggered reveal animations
- [Framer Motion](https://www.framer.com/motion/) — Component transitions
- [React Fast Marquee](https://www.react-fast-marquee.com/) — Infinite scroll banners

**Payments (Future)**
- [@stripe/react-stripe-js](https://stripe.com/docs/stripe-js/react) — Stripe Elements for React
- [@stripe/stripe-js](https://stripe.com/docs/js) — Stripe.js loader

**Notifications**
- [SweetAlert2](https://sweetalert2.github.io/) — Toast & modal alerts
- [React Tooltip](https://react-tooltip.com/) — Accessible tooltips

**Utilities**
- [date-fns](https://date-fns.org/) — Date formatting and manipulation
- [Axios](https://axios-http.com/) — HTTP client with interceptors
- [React Icons](https://react-icons.github.io/react-icons/) — Icon library
- [React Spinners](https://www.davidhu.io/react-spinners/) — Loading indicators

---

## 🚀 Getting Started

### Prerequisites
- Node.js `>= 18`
- npm

### Installation

```bash
# Clone the repository
git clone https://github.com/ishtiakalhumaidi/bloodgrid-client.git
cd bloodgrid-client

# Install dependencies
npm install

# Create environment file
cp .env.example .env.local

# Start the development server
npm run dev
```

### Environment Variables

Create a `.env.local` file with your Firebase and ImgBB credentials:

```env
VITE_apiKey=your_firebase_api_key
VITE_authDomain=your_project.firebaseapp.com
VITE_projectId=your_project_id
VITE_storageBucket=your_project.appspot.com
VITE_messagingSenderId=your_sender_id
VITE_appId=your_app_id
VITE_imgbb_api_key=your_imgbb_api_key
```

> ⚠️ **Never commit `.env.local` to version control.**

### Build for Production

```bash
npm run build
```

The build output will be in the `dist/` directory, ready for Firebase Hosting deployment.

---

## 📁 Project Structure

```
bloodgrid-client/
├── public/                        # Static assets
├── src/
│   ├── api/                       # API service functions
│   ├── assets/                    # Images, fonts, static files
│   ├── components/
│   │   ├── Logo/                  # Brand logo component
│   │   ├── Theme/                 # Dark/light mode toggle
│   │   ├── common/                # Reusable UI (Loader, Navbar, Footer, etc.)
│   │   └── pdf/                   # PDF document components (@react-pdf/renderer)
│   ├── contexts/
│   │   └── AuthContext/           # Firebase auth context provider
│   ├── firebase/
│   │   └── firebase.config.js     # Firebase initialization
│   ├── hooks/
│   │   ├── useAuth.jsx            # Auth context consumer hook
│   │   ├── useAxios.jsx           # Standard Axios instance hook
│   │   ├── useAxiosSecure.jsx     # JWT-intercepted Axios instance hook
│   │   ├── useCurrentDateTime.jsx # Real-time date/time formatter hook
│   │   └── useRole.jsx            # Backend role resolution hook (TanStack Query)
│   ├── layouts/
│   │   └── MainLayout.jsx         # Root layout with Navbar + Footer
│   ├── pages/
│   │   ├── Home/                  # Landing page with AOS animations
│   │   ├── AboutUs.jsx            # Platform about page
│   │   ├── SearchDonor.jsx        # Public donor directory with filters
│   │   ├── Forbidden.jsx          # 403 access denied page
│   │   ├── auth/                  # Login, Register pages
│   │   ├── blogs/                 # Blog list, details, create, manage
│   │   ├── dashboard/             # Role-specific dashboards
│   │   │   ├── admin/             # Admin control panel
│   │   │   ├── donor/             # Donor personal dashboard
│   │   │   └── volunteer/         # Volunteer dashboard
│   │   ├── donationRequest/       # Request CRUD + status management
│   │   ├── Fund/                  # Stripe funding page (future)
│   │   └── Policy/                # Terms, privacy policy pages
│   ├── router/
│   │   └── Router.jsx             # Central route configuration
│   ├── routes/
│   │   ├── PrivateRoute.jsx       # Base auth guard
│   │   ├── AdminRoute.jsx         # Admin-only guard
│   │   ├── VolunteerRoute.jsx     # Volunteer-only guard
│   │   ├── AdminVolunteerRoute.jsx # Union access guard
│   │   └── DonorRoute.jsx         # Donor-only guard
│   ├── utils/
│   │   └── helpers.js             # Utility functions
│   ├── App.jsx                    # Root component
│   ├── main.jsx                   # Entry point (React 19 createRoot)
│   └── index.css                  # Tailwind directives + custom styles
├── firebase.json                  # Firebase hosting config
├── vite.config.js                 # Vite configuration
├── package.json
└── README.md
```

---

## 🔑 Key Architectural Decisions

### 1. Five-Layer Route Guarding System
The application implements five distinct route guards, each with dual validation (Firebase auth + backend role):

```jsx
// AdminRoute.jsx — Strictest guard
const AdminRoute = ({ children }) => {
  const { user, isLoading } = useAuth();
  const { role, isRoleLoading } = useRole();

  if (isLoading || isRoleLoading) return <Loader />;
  if (!user || role !== "admin") return <Navigate to="/forbidden" />;
  return children;
};
```

- **PrivateRoute** — Any authenticated user (Firebase token valid)
- **DonorRoute** — Authenticated + role === "donor"
- **VolunteerRoute** — Authenticated + role === "volunteer"
- **AdminVolunteerRoute** — Authenticated + role ∈ {"admin", "volunteer"} (union access for shared operations like status updates)
- **AdminRoute** — Authenticated + role === "admin" (full CRUD, user management, blog moderation)

Each guard shows a `<Loader />` during the role-resolution phase, preventing flash-of-unauthorized-content (FOUC) before the backend confirms permissions.

### 2. Axios Secure with JWT Interceptors
The `useAxiosSecure` hook creates an Axios instance with two interceptors:

**Request Interceptor:**
```javascript
axiosSecure.interceptors.request.use((config) => {
  config.headers.Authorization = `Bearer ${user.accessToken}`;
  return config;
});
```

**Response Interceptor:**
```javascript
axiosSecure.interceptors.response.use(
  (res) => res,
  async (error) => {
    const status = error.response?.status;
    if (status === 403) navigate("/forbidden");
    else if (status === 401) {
      await logOut();
      navigate("/auth/login");
    }
    return Promise.reject(error);
  }
);
```

This provides:
- **Automatic token attachment** — No manual header management in service functions
- **Graceful degradation on 401** — Firebase logout + redirect to login, clearing stale auth state
- **Permission boundary feedback** — 403 redirects to a dedicated `/forbidden` page instead of generic errors
- **Singleton interceptor pattern** — `interceptorsSet` flag prevents duplicate interceptor registration on re-renders

### 3. Real-Time Role Resolution via TanStack Query
The `useRole` hook fetches the user's role from the backend on mount:

```javascript
const useRole = () => {
  const { user } = useAuth();
  const axiosSecure = useAxiosSecure();

  const { data: role, isLoading: isRoleLoading } = useQuery({
    queryKey: ["userRole", user?.email],
    enabled: !!user?.email,
    queryFn: async () => {
      const res = await axiosSecure.get(`/user-role?email=${user?.email}`);
      return res.data.role;
    },
  });

  return { role, isRoleLoading };
};
```

Key design decisions:
- **Query key includes email** — Invalidates cache when users switch accounts
- **Enabled flag** — Prevents firing requests when no user is logged in
- **Shared across route guards** — The same hook powers all five route guards, ensuring consistent role data
- **Background refetching** — TanStack Query automatically refetches on window focus, keeping role state fresh

### 4. PDF Report Generation Client-Side
The platform uses `@react-pdf/renderer` to generate downloadable PDF reports of donation request data:

```jsx
import { Document, Page, Text, View, StyleSheet } from "@react-pdf/renderer";

const DonationReportPDF = ({ data }) => (
  <Document>
    <Page style={styles.page}>
      <View style={styles.header}>
        <Text>BloodGrid Donation Report</Text>
      </View>
      <View style={styles.table}>
        {/* Render data.rows as formatted table */}
      </View>
    </Page>
  </Document>
);
```

This eliminates server-side PDF generation overhead and allows instant download without backend round-trips.

### 5. Blog Content Governance (Draft → Published)
The blog system implements a content moderation workflow:

- **Any authenticated user** can create blogs (status defaults to `draft`)
- **Public feed** (`/blogs`) queries only `status === "published"` via backend filter
- **Admin dashboard** shows all blogs with status filters (`draft`, `published`)
- **Admin-only actions:** Publish, Unpublish, Delete
- **XSS Protection:** `DOMPurify` sanitizes rendered HTML before DOM insertion

This creates a safe content pipeline where community contributions are reviewed before public visibility.

### 6. Donation Request Status Machine
Blood donation requests follow a four-state lifecycle:

```
PENDING → INPROGRESS → DONE
   ↓
CANCELED
```

- **Donors** — Create, edit, delete their own requests; filter by status
- **Volunteers** — View all requests, update status (INPROGRESS, DONE, CANCELED)
- **Admins** — Full CRUD on all requests, plus user management

The status transitions are enforced at both the UI level (conditional buttons) and the API level (backend validation).

---

## 🗺️ Roadmap

- [ ] **Stripe Payment Flow** — Complete the donation-based funding system with Stripe Checkout
- [ ] **Real-Time Notifications** — Socket.io integration for instant request status updates
- [ ] **PWA Support** — Service worker for offline access to donor directory
- [ ] **Geolocation Search** — GPS-based nearest donor discovery with map integration
- [ ] **E2E Testing** — Playwright tests covering critical flows (login → create request → volunteer updates status → PDF download)
- [ ] **i18n** — Multi-language support for Bengali and English
- [ ] **Admin Analytics** — Charts for donation trends, blood group distribution, request completion rates
- [ ] **SMS Notifications** — Twilio integration for urgent blood request alerts to nearby donors
- [ ] **Blood Camp Events** — Event creation and RSVP system for organized donation drives

---

## 🤝 Contributing

Contributions are welcome! Please open an issue or submit a pull request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License.

---

<div align="center">

**🩸 Every drop counts. Save a life today.**

Built with ❤️ by [Ishtiak Al Humaidi](https://github.com/ishtiakalhumaidi)

</div>
