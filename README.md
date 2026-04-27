# Rentalin App - Dashboard Slicing

Rentalin App is a modern rental management dashboard built with Nuxt 3 and Tailwind CSS. This project focuses on high-quality UI/UX slicing with a mobile-first approach, following strict design tokens and data management conventions.

## 🚀 Tech Stack

- **Framework:** [Nuxt 3](https://nuxt.com/) (Vue 3 Composition API)
- **Styling:** [Tailwind CSS](https://tailwindcss.com/)
- **Icons:** [Lucide Vue Next](https://lucide.dev/guide/packages/lucide-vue-next)
- **State Management:** Vue 3 Reactive APIs (ref, computed)
- **Data Source:** Local JSON Dummy Files

## 🛠️ Project Structure

```text
rentalin-app/
├── app/
│   ├── assets/             # Global CSS and fonts
│   ├── components/
│   │   ├── base/           # Reusable UI components (Buttons, Inputs, etc.)
│   │   ├── dashboard/      # Charts and Stat cards
│   │   ├── layout/         # Sidebar, Header, etc.
│   │   └── users/          # User management specific components
│   ├── data/
│   │   └── dummy/          # Centralized dummy JSON data (Mandatory)
│   └── pages/              # Application routes
├── public/                 # Static assets
└── nuxt.config.ts          # Nuxt configuration
```

## 🎨 Design Tokens

### Colors
- **Primary:** `#FF5A1F` (Orange) - Used for primary actions and active states.
- **Secondary:** `#6D28D9` (Purple) - Used for branding and specific status badges.
- **Background:** `slate-100` (`#F1F5F9`) for main areas, `white` for cards.
- **Text:** `slate-950` for headings, `slate-600` for subtitles.

### Status Badges
- **Success (Available):** Bg `#F0FDF4`, Text `#166534`
- **Customer:** Bg `#F5F3FF`, Text `#6D28D9`
- **Churned:** Bg `#F8FAFC`, Text `#475569`

## 📊 Dummy Data Convention (Critical)

**All components MUST use data from local JSON files.** Hardcoding data directly into templates or `<script setup>` is strictly prohibited.

- **Location:** `app/data/dummy/*.json`
- **Usage Pattern:**
  ```vue
  <script setup lang="ts">
  import usersData from '~/data/dummy/users.json'
  const users = ref(usersData)
  </script>
  ```

## ⚙️ Getting Started

### Prerequisites
- Node.js (Latest LTS version recommended)
- npm or pnpm

### Installation
1. Clone the repository
2. Navigate to the project directory:
   ```bash
   cd rentalin-app
   ```
3. Install dependencies:
   ```bash
   npm install
   ```

### Development
Start the development server:
```bash
npm run dev
```
Open [http://localhost:3000](http://localhost:3000) in your browser.

### Build
Build the application for production:
```bash
npm run build
```
Preview the production build:
```bash
npm run preview
```

## 📱 Mobile-First Approach
The application is designed to be fully responsive.
- Sidebar collapses into a hamburger menu on mobile.
- Complex tables transition into card-based list views for better accessibility.

