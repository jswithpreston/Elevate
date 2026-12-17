# Elevate

A personal productivity app for tasks, goals and habits, all in one place, with streaks to keep you consistent.

> **Status:** in active development. See [PROJECT_PLAN.md](PROJECT_PLAN.md) for the roadmap.

## Features

- Sign up, login, email code verification and password reset (Supabase Auth)
- Onboarding flow
- **Tasks** with start dates and deadlines
- **Goals** with progress, categories and priorities
- **Habits** with streak tracking
- Notifications, profile, appearance (light/dark) settings

## Tech stack

React Native (Expo Router) · TypeScript · Supabase (Auth + Postgres) · Expo Notifications

## Run it

```bash
npm install
cp .env.example .env   # add your Supabase URL and anon key
npx expo start
```

Built by [Preston](https://github.com/jswithpreston).
