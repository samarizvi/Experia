# Experia

**Experience. Experiment. Evolve.**

Experia is an experiential learning platform built around realistic, interactive workplace simulations.

## What Is Implemented

- **Interactive 3D Landing Page (`/`)**
  - Real-time 3D collaborative startup office built with React Three Fiber and Three.js (scroll-linked camera choreography, mouse parallax, dynamic lighting shifts, and stylized articulated characters with idle animations).
  - Six connected story scenes: Hero, Meet the People (interactive character profiles), The Crisis, Interactive Decision Preview, Explore Four Worlds (click/tap selection with keyboard accessibility), and Closing CTA.
  - WebGL error boundary fallback and clean branded loading backdrop (`prefers-reduced-motion` respected).
- **Playable Simulation Engine (`/simulate` & `/simulate/startup-under-pressure`)**
  - Reusable, scenario-agnostic engine in `src/simulation/` supporting difficulty selection (`Beginner`, `Intermediate`, `Advanced`), branching stages, mission objectives, resource/metric tracking, team conversation memory, free-text decision intent matching with clarification prompts, and a transparent rubric-based **Growth Report** with replay support.
  - First playable scenario: **Startup Under Pressure** (Project Lead role with three distinct teammates: Arjun Rao, Elena Morales, and Noah Lindqvist).
  - Other three worlds (*Hospital on a Critical Day*, *The Event Crisis*, *The Difficult Conversation*) are currently available as landing-page previews.
- **Simulation AI Provider Architecture**
  - The frontend currently runs standalone on the **deterministic scripted provider** (`createScriptedFallbackProvider()`), so no backend or API key is required to play.
  - A minimal zero-dependency Gemini backend proxy (`server/index.mjs`) and `.env.example` are retained in the repository for future reactivation.

## Tech Stack

- React 19, Vite 6, TypeScript 5
- Tailwind CSS v4
- React Router v7
- Three.js, React Three Fiber, Drei
- Motion for React & Lucide React

## Getting Started

```bash
npm install
npm run dev      # Start frontend dev server (works standalone)
npm run build    # Type-check (tsc -b) and build production bundle
npm run preview  # Preview production build locally
```

### Optional Backend (for future Gemini reactivation)

The frontend does **not** require the backend right now. To test the preserved backend separately:

```bash
cp .env.example .env
# Add your GEMINI_API_KEY in .env (never commit .env)
npm run server
```

## Project Structure

- `src/pages/` — `LandingPage.tsx`, `SimulationPage.tsx`
- `src/components/` — shared UI, `ScrollToTop.tsx`, 3D scene (`three/`), and simulation views (`simulation/`)
- `src/simulation/` — reusable engine, types, evaluator, AI provider interface, and scenario configs
- `src/data/` — landing-page story data
- `src/assets/` — editorial photography previews
- `server/` — optional zero-dependency Node API proxy for Gemini
