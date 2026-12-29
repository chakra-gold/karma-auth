# Changelog

All notable changes to this project are documented in this file.
Format based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [0.2.0] - 2024-07-23

### Changed

- Header component update.
- README title, clone URL and author line corrected; package renamed to `karma-auth`, with an `author` field.

## [2024-07-05]

### Added

- Next.js 14 App Router app with Clerk authentication (sign-in and sign-up pages, `middleware.ts`).
- `/todos` board with four columns (Unassigned, Todo, In Progress, Done), drag and drop with dnd-kit and modals to create and edit TODOs.
- Supabase client, server and error helpers, with typed database models, connected through a Clerk JWT.
- Material UI interface, `.env.local.example` and ESLint (Airbnb) setup.
