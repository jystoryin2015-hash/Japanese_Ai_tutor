# Japanese AI Tutor - Development Guidelines

This repository contains the source code for the Japanese AI Tutor application, developed with **React 19**, **TypeScript**, and **Vite 8**.

## Getting Started

### Prerequisites
- **Node.js** (v18 or higher recommended)
- **npm** (v10 or higher recommended)

### Installation
If you encounter permission/cache issues when running `npm install`, please use the temporary local cache:
```bash
npm install --cache /tmp/npm-cache-japanese-ai-tutor
```

### Available Scripts
- `npm run dev`: Starts the local development server.
- `npm run build`: Compiles TypeScript and builds the production bundle.
- `npm run lint`: Runs `oxlint` for fast code linting.
- `npm run preview`: Previews the production build locally.

## Project Structure
- `src/main.tsx`: Application entry point.
- `src/App.tsx`: Main React component.
- `src/assets/`: Public/static assets.
- `src/components/`: Directory for reusable UI components.
- `src/hooks/`: Custom React hooks.
- `src/services/`: API client and services.

## Development Conventions
- **TypeScript:** Strict type checks. Avoid using `any` type casts or suppressing TypeScript errors unless absolutely unavoidable.
- **Styling:** Prefer standard CSS / CSS Modules for custom styling to keep components lightweight and flexible.
- **Components:** Functional components with React Hooks. Clean composition and separate business logic from presentation.
