<h1 align="center">Muhammad Syukron — Developer Portfolio</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white" alt="Three.js" />
  <img src="https://img.shields.io/badge/Framer_Motion-0055FF?style=flat-square&logo=framer&logoColor=white" alt="Framer Motion" />
</p>

<p align="center">
  <a href="https://sykrnnn-dev.vercel.app"><strong>Live Portfolio →</strong></a>
</p>

Personal portfolio web application built with **Next.js**, **TypeScript**, and **Tailwind CSS**, featuring interactive 3D visuals with **Three.js**, motion transitions with **Framer Motion**, project showcases, and a contact form backed by **Resend**.

## Key Features

- **Interactive 3D & Motion UI:** 3D scene rendering with Three.js and smooth section/modal transitions powered by Framer Motion.
- **Project & Experience Showcase:** Structured presentation of web development, Web3, and decision support system projects alongside downloadable CV assets.
- **Contact & Inquiry Endpoint:** Integrated contact form and API route (`/api/contact`) using Resend for message delivery.
- **Responsive Layout:** Styled with Tailwind CSS (`tailwind.config.ts` and `postcss.config.mjs`) for desktop and mobile viewports.

## Tech Stack

- **Framework & Language:** Next.js, React, TypeScript
- **Styling & Animation:** Tailwind CSS, PostCSS, Three.js, Framer Motion
- **Email & Deployment:** Resend API, Vercel

## Project Structure

```text
Portofolio/
├── app/                # Next.js App Router pages, layouts, and API routes
├── next.config.mjs     # Next.js configuration
├── package.json        # Dependencies and npm scripts
├── postcss.config.mjs  # PostCSS configuration
├── tailwind.config.ts  # Tailwind CSS theme configuration
└── tsconfig.json       # TypeScript compiler configuration


Getting Started
Clone the repository:

Bash
git clone [https://github.com/SyukronJR/Portofolio.git](https://github.com/SyukronJR/Portofolio.git)
cd Portofolio
Install dependencies:

Bash
npm install
Configure environment variables:
Create a .env.local file in the root directory and add the required environment variables (such as RESEND_API_KEY for the /api/contact email endpoint).

Run in development mode:

Bash
npm run dev
Verify production build:

Bash
npm run build
Author
Muhammad Syukron

Portfolio: sykrnnn-dev.vercel.app

GitHub: github.com/SyukronJR

LinkedIn: linkedin.com/in/muhammadsyukron852

Email: muhammadsyukron.dev@gmail.com
