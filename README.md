# Trello's like by KARMA.yt

This project is a simple authentication experiment using Google, Apple, Email, and SMS, with an application similar to Trello. It is a comprehensive example of integrating Next.js with Supabase, Clerk, and Material UI to create a robust TODO application. It showcases CRUD operations, authentication, and a modern UI design.

## Overview

In this code, we will build a CRUD application by combining three major technologies. We will use Clerk for authentication, Supabase for the database, and Next.js as a framework.
You will also learn in this experiment:
 - How to create a Route Handler with the Next.js 14 App Router?
 - How to set up an authentication system with Clerk?
 - How to establish a Supabase connection with a JWT token?

A migration to Tailwind CSS and a payments integration were planned; neither is in the repository.

## Recap (2024)

- **05/07/2024**: first commit with the whole app: Clerk sign-in and sign-up pages, a protected `/todos` board with four columns (Unassigned, Todo, In Progress, Done), drag and drop with dnd-kit, create and edit modals, and Supabase as the database through a Clerk JWT.
- **23/07/2024**: header and README touch-ups, version 0.2.0.
- **Status:** stopped, no commits since 23/07/2024.

## Features

- **CRUD Operations**: Create, read, update, and delete your TODOs.
- **Authentication**: Secure user authentication using Clerk.
- **Database**: Supabase integration for backend storage.
- **UI**: Sleek user interface with Material UI.

## Stack

- **Next.js 14.0.4** (App Router) · React 18 · TypeScript 5
- **Clerk** (`@clerk/nextjs` 5) for authentication, with `middleware.ts` protecting the app routes
- **Supabase** (`@supabase/supabase-js`, `@supabase/ssr`) for the TODOs
- **Material UI 5** (Emotion), dnd-kit, react-hot-toast, date-fns
- ESLint with the Airbnb config

## Getting Started

- Node.js
- pnpm, npm, or yarn
- Clerk and Supabase installations must be done, and the API keys must be in the .env.local file
  (copy `.env.local.example` and fill in the Clerk and Supabase values).

Clone the repository:

```bash
git clone https://github.com/chakra-gold/karma-auth.git
 ```

Set up the environment:

```bash
cp .env.local.example .env.local
```

Install dependencies:

```bash
pnpm install
# or
npm install
# or
yarn install
```
Run the development server:

```bash
pnpm dev
# or
npm run dev
# or
yarn dev
```

Other scripts: `pnpm build`, `pnpm start` and `pnpm lint`. There are no tests.

History: [CHANGELOG.md](CHANGELOG.md).

Diogo "Karma" Tzion <dg@karma.yt>
License: MIT