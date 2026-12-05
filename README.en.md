# Studifire

**Languages:** [Português](README.md) | [English](README.en.md)

> Mobile study-management app with AI, offline-first, built with React Native and Expo.

![Expo](https://img.shields.io/badge/Expo-~53-000020?logo=expo)
![React Native](https://img.shields.io/badge/React_Native-0.79-61DAFB?logo=react)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react)
![SQLite](https://img.shields.io/badge/SQLite-local-003B57?logo=sqlite)
![Test Suites](https://img.shields.io/badge/test_suites-44%2F44_passing-brightgreen)
![Tests](https://img.shields.io/badge/tests-266%2F266_passing-brightgreen?logo=jest)
![License](https://img.shields.io/badge/License-ISC-blue)

## Overview

**Studifire** is a mobile application for organizing and tracking study sessions. Users can manage subjects and topics, time their study sessions (free mode or Pomodoro), receive daily reminders, take review quizzes, and follow their progress, streak, and goals — with all data stored locally on the device.

The project was developed as a final-year capstone project (TCC) and puts into practice relevant mobile engineering topics: domain-driven modular architecture, offline-first persistence with SQLite, AI API integration, native device capabilities, and an automated test suite.

## Core features

| Area | Description |
|---|---|
| Subjects and topics | Full CRUD, pinned subjects, topic completion, and AI-assisted topic generation |
| Study timer | Free stopwatch and Pomodoro, with a global timer across screens and a focus mode |
| AI chat | Context-aware tutor that considers the user's subjects, study time, and streak |
| Spaced review | FSRS-lite model (difficulty + due date) and post-session quizzes |
| History and metrics | Sessions by period, activity heatmap, and a daily agenda |
| Goals | Weekly global goal and per-subject goals |
| Reminders | Recurring local notification at a configurable time |
| Gamification | Streak, badges, and a progress ring |
| Theming | Persisted light and dark modes |
| Offline-first | All data stored locally in SQLite; AI features are optional |

## Tech stack

| Layer | Technologies |
|---|---|
| Application | React Native 0.79, React 19, Expo ~53, JavaScript |
| Navigation | React Navigation 7 (Stack) |
| Persistence | expo-sqlite (hand-written SQL + migrations), AsyncStorage |
| Native capabilities | expo-notifications, expo-image-picker, expo-document-picker, expo-file-system, expo-crypto, expo-linear-gradient, expo-blur, expo-splash-screen, expo-updates |
| UI | react-native-svg, custom components |
| Artificial intelligence | Groq API (default model `openai/gpt-oss-20b`) |
| Testing | Jest, jest-expo, @testing-library/react-native, sql.js (in-memory SQLite) |

## Testing status: all suites green

The project is backed by an automated test suite covering boot, authentication, timer, quizzes, chat, theming, and business rules. **All test suites pass.**

| Metric | Result |
|---|---|
| Test suites | **44 / 44 passing** |
| Individual tests | **266 / 266 passing** |
| Snapshots | 0 |

```text
Test Suites: 44 passed, 44 total
Tests:       266 passed, 266 total
Snapshots:   0 total
```

Dedicated test suites also cover security-sensitive behavior: session validation, data-ownership checks, and SQL injection prevention.

## Engineering highlights

- **Domain-driven modular architecture**: clear separation between `features/` (domain screens and rules), `core/` (database and API infrastructure), and `shared/` (theme, timer, and reusable utilities).
- **Offline-first**: local SQLite database with idempotent, versioned migrations; the app works without an internet connection.
- **Quality assured by tests**: **44 suites and 266 automated tests**, all green.
- **Security covered by tests**: session validation, data ownership, and SQL injection prevention each have dedicated test suites.
- **Resilience**: global `ErrorBoundary`, structured errors with stable codes, and defensive migrations.
- **Mobile UX**: global timer with a floating bar, focus mode, first-run tutorial, light/dark theme, and complete camera and gallery permission handling.
- **Optional AI integration**: graceful degradation when no API key or connection is available.

## Project structure

```
Studifire-2/
├── AGENTS.md                  # Development guidelines
├── .gitignore
├── .opencode/                 # Development tooling configuration
└── Studify/                   # Expo application
    ├── App.js                 # Bootstrap: session, theme, splash, and navigation
    ├── index.js               # Entry point (registerRootComponent)
    ├── app.json
    ├── app.config.js
    ├── eas.json
    ├── babel.config.js
    ├── package.json
    ├── assets/                # Build icons and splash screen
    ├── img/                   # Application images
    ├── src/
    │   ├── core/              # Database (SQLite) and AI API client
    │   ├── features/          # Domain modules (auth, subjects, study, chat, progress, profile, reminders)
    │   ├── shared/            # Theme, timer, hooks, constants, and utilities
    │   ├── components/        # Reusable UI components
    │   ├── screens/           # Application screens
    │   ├── styles/            # Per-screen/component styles
    │   ├── hooks/             # Reusable hooks
    │   └── services/          # Data-access layer
    └── test/                  # Jest suites (base and review/quiz/planner)
```

## Prerequisites

- Node.js 20+ (LTS) and npm
- Android/iOS device with **Expo Go** installed on the same Wi-Fi network, **or** an Android emulator
- Optional: Groq API key for AI features

## Installation

```bash
# Clone the repository
git clone <REPOSITORY_URL>
cd Studifire-2/Studify

# Install dependencies
npm install

# Configure environment variables (optional, for AI)
cp .env.example .env
```

Edit the `.env` file:

```env
EXPO_PUBLIC_GROQ_API_KEY=your_api_key_here
EXPO_PUBLIC_GROQ_MODEL=openai/gpt-oss-20b
EXPO_PUBLIC_DB_NAME=studify.db
```

> Without an API key, the app still works normally; only the AI-powered features are unavailable.

## Running the app

```bash
npx expo start
```

- **Physical device**: scan the QR Code with Expo Go.
- **Android emulator**: press `a` in the terminal.
- **iOS**: press `i` (requires macOS).
- **Clear cache**: `npx expo start -c`.

## Running the tests

```bash
npm test          # runs all suites
npm run test:watch
```

## Usage examples

Main application flow:

1. **Sign up / Log in** — create an account and a local session.
2. **New subject** — add topics manually or generate suggestions with AI.
3. **Study** — open a subject and start the timer (free mode or Pomodoro).
4. **Review** — take quizzes on due topics according to spaced review.
5. **Track** — check progress, history, heatmap, streak, and goals.
6. **Chat with AI** — ask study questions using the context of your subjects.
7. **Set reminders** — enable the daily notification at the desired time.

Consuming modules in the new architecture:

```js
import { getSessionUser, useUserId } from '../features/auth';
import { carregarMaterias, criarMateria } from '../features/subjects';
import { gerarQuiz } from '../features/chat';
import { buildWeeklyPlan } from '../features/study';
import { useTheme } from '../shared/theme/ThemeContext';
import { getDb } from '../core/db/client';
```

## Team

| Member | Role |
|---|---|
| **Gustavo** | Application developer |
| **Gabriel Rodrigues Melo** | Designer / Documentation |

## Academic context

Developed as a final-year capstone project (TCC), focused on mobile development, software architecture, and quality through automated testing.

## License

ISC — as defined in `Studify/package.json`.
