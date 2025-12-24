<a name="readme-top"></a>

<br />
<div align="center">
  <img src="public/file.svg" alt="Scripture Logo" width="80" height="80">

  <h3 align="center">Scripture</h3>

  <p align="center">
    A Modern, Full-Stack Blogging Platform for Writers & Readers.
    <br />
    <br />
    <a href="https://scripture-pb.vercel.app/">View Demo</a>
    ·
    <a href="https://github.com/yourusername/scripture/issues">Report Bug</a>
    ·
    <a href="https://github.com/yourusername/scripture/issues">Request Feature</a>
  </p>
</div>

<div align="center">
  <img src="https://img.shields.io/badge/Next.js_15-black?style=for-the-badge&logo=next.js&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Prisma_ORM-2D3748?style=for-the-badge&logo=prisma&logoColor=white" alt="Prisma" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Clerk_Auth-6C47FF?style=for-the-badge&logo=clerk&logoColor=white" alt="Clerk" />
</div>

<br />

<details>
  <summary>Table of Contents</summary>
  <ol>
    <li><a href="#-about-the-project">About The Project</a></li>
    <li><a href="#-key-features">Key Features</a></li>
    <li><a href="#-tech-stack">Tech Stack</a></li>
    <li><a href="#-architecture">Architecture</a></li>
    <li><a href="#-getting-started">Getting Started</a></li>
    <li><a href="#-database-setup">Database Setup</a></li>
    <li><a href="#-contributing">Contributing</a></li>
  </ol>
</details>

---

## 📝 About The Project

**Scripture** is a robust blogging platform built to provide a seamless writing and reading experience. It leverages the latest **Next.js 15** features, including Server Actions and the App Router, to deliver high performance and SEO optimization.

Whether you want to publish articles, manage a dashboard of content, or engage with other writers through comments and likes, Scripture provides the tools needed for a modern content ecosystem.

---

## 🔥 Key Features

- **✍️ Rich Text Editing**
  Integrated **React Quill** for a seamless writing experience with formatting support.
  
- **🔐 Secure Authentication**
  Powered by **Clerk** for secure user management (Sign Up, Sign In) and profile handling.

- **📊 Writer Dashboard**
  A dedicated dashboard to manage articles, create new content, and edit existing posts.

- **💬 Interactive Engagement**
  Full commenting system and "Like" functionality to foster community interaction.

- **🔍 Smart Search**
  Real-time search functionality to filter articles and find content quickly.

- **🖼️ Image Management**
  Integration with **Cloudinary** and **ImageKit** for optimized image storage and delivery.

- **⚡ Modern UI/UX**
  Built with **Radix UI** primitives and **Tailwind CSS**, featuring dark mode support and smooth **Framer Motion** animations.

---

## ⚙️ Tech Stack

| Category | Technology | Description |
| :--- | :--- | :--- |
| **Framework** | <img src="https://img.shields.io/badge/Next.js_15-000000?style=flat&logo=next.js&logoColor=white"/> | App Router, Server Actions, and Turbopack for fast dev. |
| **Language** | <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white"/> | Strictly typed for maintainability. |
| **Database** | <img src="https://img.shields.io/badge/Prisma-2D3748?style=flat&logo=prisma&logoColor=white"/> | ORM for type-safe database interactions with PostgreSQL. |
| **Auth** | <img src="https://img.shields.io/badge/Clerk-6C47FF?style=flat&logo=clerk&logoColor=white"/> | Complete authentication and user management suite. |
| **Styling** | <img src="https://img.shields.io/badge/Tailwind-38B2AC?style=flat&logo=tailwind-css&logoColor=white"/> | Utility-first CSS with `tailwindcss-animate`. |
| **Validation** | <img src="https://img.shields.io/badge/Zod-3E67B1?style=flat&logo=zod&logoColor=white"/> | Schema validation for forms and API data. |

---

## 🏗 Architecture

**Scripture** utilizes the Next.js 15 Server Actions model, reducing the need for separate API routes.

```mermaid
graph TD
    subgraph Client
        Browser[User Browser]
    end

    subgraph Server
        Next[Next.js App Router]
        Actions[Server Actions]
    end

    subgraph Database
        Prisma[Prisma ORM]
        DB[(PostgreSQL)]
    end

    subgraph External
        Clerk[Clerk Auth]
        Cloudinary[Image Storage]
    end

    Browser -->|Interacts| Next
    Next -->|Auth Check| Clerk
    Next -->|Mutations (Create/Like)| Actions
    Actions -->|Query/Update| Prisma
    Prisma -->|SQL| DB
    Actions -->|Uploads| Cloudinary
```
---

## 🧰 Getting Started

Follow these steps to set up the project locally.

### Prerequisites

* **Node.js** (v18+)
* **npm** or **yarn**
* **PostgreSQL Database** (Local or Neon/Supabase)

### Installation

1. **Clone the repository**
```bash
git clone [https://github.com/yourusername/scripture.git](https://github.com/yourusername/scripture.git)
cd scripture

```


2. **Install dependencies**
```bash
npm install

```


3. **Environment Variables**
Create a `.env` file in the root directory and add the following keys:
```env
# Database
DATABASE_URL="postgresql://..."

# Clerk Auth
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up

# Cloudinary / ImageKit (If using)
NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME=...
CLOUDINARY_API_KEY=...
CLOUDINARY_API_SECRET=...

```


4. **Run Migrations**
Apply the existing Prisma migrations to your database:
```bash
npx prisma migrate dev

```


5. **Start Development Server**
```bash
npm run dev

```



---

## 🗄️ Database Setup

This project uses **Prisma** with a schema that likely includes `User`, `Article`, `Comment`, and `Like` models.

* **Generate Client:** `npm run postinstall` (runs automatically after install).
* **Push Schema:** If you make changes to `schema.prisma`:
```bash
npx prisma db push

```


* **Studio:** To view your data visually:
```bash
npx prisma studio

```



---

## 📂 Project Structure

```text
scripture/
├── src/
│   ├── actions/          # Server Actions (CRUD, Likes, Comments)
│   ├── app/              # Next.js App Router (Pages & Layouts)
│   │   ├── (auth)/       # Sign-in/Sign-up routes
│   │   ├── (home)/       # Landing page
│   │   ├── dashboard/    # Writer dashboard
│   │   └── articles/     # Public article views
│   ├── components/       # Reusable UI components
│   │   ├── ui/           # Radix UI primitives
│   │   ├── home/         # Homepage specific components
│   │   └── articles/     # Editors & Article displays
│   └── lib/              # Utilities & Prisma Client
├── prisma/               # Database schema & migrations
└── public/               # Static assets

```

---

## 🔧 Contributing

Contributions are welcome!

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/NewFeature`)
3. Commit your Changes (`git commit -m 'Add NewFeature'`)
4. Push to the Branch (`git push origin feature/NewFeature`)
5. Open a Pull Request

---

## 🚀 Follow Me

<div align="center">
  <a href="https://github.com/priyanshubh">
    <img src="https://img.shields.io/badge/github-%23121011.svg?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  </a>
  <a href="https://linkedin.com/in/priyanshu-bharti">
    <img src="https://img.shields.io/badge/linkedin-%230077B5.svg?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://priyanshubharti.vercel.app">
    <img src="https://img.shields.io/badge/Portfolio-%23000000.svg?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" />
  </a>
</div>

<br /> <p align="center">Built with ❤️ by <a href="https://www.google.com/search?q=https://github.com/priyanshubh">Priyanshu Bharti</a></p>
