# Lunora - Project Structure & Technology Stack

## Overview
Lunora is a personal ambient sound generator web application built with modern web technologies. It allows users to layer and customize audio soundscapes for focus, relaxation, and productivity. The app is fully self-contained and can be deployed on any personal website.

---

## Technology Stack

### Core Framework & Build Tools
- **Astro 6.4.4** - Static site generator and web framework for building fast, modern websites
- **React 19.2.7** - JavaScript library for building interactive UI components
- **Vite** - Next-generation frontend build tool (used by Astro for development and bundling)
- **TypeScript 7.0.2** - Typed superset of JavaScript for better development experience

### State Management
- **Zustand 4.4.3** - Lightweight state management library for managing app state (sounds, settings, presets, etc.)
  - Stores included: `sound.ts`, `settings.ts`, `preset.ts`, `note.ts`, `todo.ts`, `pomodoro.ts`, `sleep-timer.ts`, `loading.ts`

### UI & Styling
- **CSS Modules** - Scoped component styling with `.module.css` files
- **PostCSS 10.5.0** - CSS transformation tool
- **PostCSS Nesting 14.0.0** - Enables nested CSS syntax support
- **Radix UI 1.5.0** - Unstyled, accessible component primitives
- **Motion 12.23.24** - Animation library for smooth transitions and effects
- **React Icons 4.11.0** - Large collection of icon libraries (FontAwesome, Heroicons, Bootstrap, etc.)

### Audio Processing
- **Howler.js 2.2.4** - JavaScript audio library for playing, controlling, and manipulating audio
- Built-in audio generators:
  - Binaural beat generator
  - Isochronic tone generator
  - Color noise generator (white, pink, brown)

### Utilities & Libraries
- **UUID 14.0.0** - Generates unique identifiers for presets and saved data
- **Deepmerge 4.3.1** - Deep merges objects (used for state management)
- **Focus Trap React 10.2.3** - Manages focus trap in modals for accessibility
- **React Hotkeys Hook 3.2.1** - Keyboard shortcut handling
- **React Wrap Balancer 1.1.0** - Text balancing for typography
- **JS Confetti 0.12.0** - Confetti animation effects
- **React YouTube 10.1.0** - YouTube player integration

### Code Quality & Linting
- **Biome 2.4.16** - Fast and unified JavaScript and TypeScript linter/formatter
- **Husky 9.1.7** - Git hooks for automated code quality checks
- **Lint Staged 17.0.7** - Runs linters on staged files
- **Commitizen 4.3.1** - Conventional commit helper

### Progressive Web App (PWA)
- **@vite-pwa/astro 1.2.0** - PWA integration for offline functionality and installability
- **Workbox Window 7.4.1** - Service worker communication library

---

## Project Structure

```
lunora/
├── src/
│   ├── components/          # Reusable React & Astro components
│   │   ├── app/            # Main application component
│   │   ├── buttons/        # Button components (play, unselect, etc.)
│   │   ├── categories/     # Sound category display and filtering
│   │   ├── checkbox/       # Custom checkbox component
│   │   ├── container/      # Layout container wrapper
│   │   ├── features/       # Features showcase section
│   │   ├── hero/           # Hero/banner section
│   │   ├── media-controls/ # Media session and playback controls
│   │   ├── modal/          # Modal dialog system
│   │   ├── modals/         # Specific modal implementations
│   │   │   ├── settings/   # Settings modal
│   │   │   ├── presets/    # Presets manager modal
│   │   │   ├── sleep-timer/
│   │   │   ├── breathing/
│   │   │   ├── binaural/
│   │   │   ├── isochronic/
│   │   │   ├── lofi/
│   │   │   ├── share-link/ # Share soundscape via URL
│   │   │   └── shortcuts/
│   │   ├── slider/         # Custom range slider
│   │   ├── snackbar/       # Toast notifications
│   │   ├── sounds/         # Sound selector grid
│   │   ├── toolbar/        # Top toolbar with menu
│   │   ├── toolbox/        # Collection of utility tools
│   │   │   ├── pomodoro/   # Pomodoro timer
│   │   │   ├── countdown/  # Countdown timer
│   │   │   ├── notepad/    # Text notes
│   │   │   └── todo/       # Todo list
│   │   └── about.astro     # About section
│   │
│   ├── constants/
│   │   └── events.ts       # Event type definitions
│   │
│   ├── contexts/
│   │   └── snackbar.tsx    # Snackbar context provider
│   │
│   ├── data/
│   │   ├── sounds.ts       # Sound catalog and metadata
│   │   ├── sounds/         # Audio files directory
│   │   └── types.d.ts      # TypeScript type definitions
│   │
│   ├── helpers/            # Utility functions
│   │   ├── binary.ts       # Binary string generation
│   │   ├── browser-detect.ts
│   │   ├── counter.ts      # Text character/word counter
│   │   ├── download.ts
│   │   ├── number.ts
│   │   ├── path.ts
│   │   ├── random.ts
│   │   ├── sound.ts
│   │   ├── styles.ts
│   │   └── wait.ts
│   │
│   ├── hooks/              # Custom React hooks
│   │   ├── use-close-listener.ts    # Detect clicks outside
│   │   ├── use-copy.ts              # Clipboard operations
│   │   ├── use-dark-theme.ts        # Dark mode detection
│   │   ├── use-keyboard-button.ts   # Keyboard event handling
│   │   ├── use-local-storage.ts     # localStorage persistence
│   │   ├── use-sound-effect.ts      # Audio playback
│   │   ├── use-sound.ts             # Sound management
│   │   └── use-ssr.ts               # Server-side rendering detection
│   │
│   ├── layouts/
│   │   └── layout.astro    # Main HTML layout and metadata
│   │
│   ├── lib/                # Library functions
│   │   ├── confetti.ts     # Confetti effect wrapper
│   │   ├── event.ts        # Event utilities
│   │   ├── modal.ts        # Modal management
│   │   ├── motion.ts       # Animation utilities
│   │   └── sounds.ts       # Sound utilities
│   │
│   ├── pages/
│   │   └── index.astro     # Home page
│   │
│   ├── stores/             # Zustand state stores (localStorage persisted)
│   │   ├── sound.ts        # Selected sounds and volumes
│   │   ├── settings.ts     # App settings
│   │   ├── preset.ts       # Saved sound presets
│   │   ├── note.ts         # Notepad content
│   │   ├── todo.ts         # Todo items
│   │   ├── pomodoro.ts     # Pomodoro timer state
│   │   ├── sleep-timer.ts  # Sleep timer state
│   │   └── loading.ts      # Loading state
│   │
│   ├── styles/             # Global styles
│   │   ├── global.css      # Root styles
│   │   ├── fonts.css       # Font definitions
│   │   ├── base/           # Base element styles
│   │   └── variables/      # CSS custom properties
│   │
│   ├── env.d.ts            # TypeScript environment type declarations
│   └── contexts/           # React context providers
│
├── public/                 # Static assets
│   ├── fonts/             # Web fonts
│   ├── sounds/            # Audio files (organized by category)
│   │   ├── animals/
│   │   ├── binaural/
│   │   ├── nature/
│   │   ├── noise/
│   │   ├── places/
│   │   ├── rain/
│   │   ├── things/
│   │   ├── transport/
│   │   └── urban/
│   ├── robots.txt         # SEO
│   ├── favicon.svg        # Favicon
│   ├── logo.svg           # App logo
│   └── assets/
│       └── pwa/           # PWA icons
│
├── assets/                # Build-time assets
├── astro.config.mjs       # Astro configuration
├── tsconfig.json          # TypeScript configuration
├── package.json           # Dependencies and scripts
├── pnpm-workspace.yaml    # pnpm workspace config
├── biome.json             # Biome linter/formatter config
├── postcss.config.cjs     # PostCSS configuration
├── Dockerfile             # Docker containerization
└── README.md              # Project documentation
```

---

## Key Features & Their Implementation

### 1. Sound Selection & Mixing
- **Component**: `src/components/app/app.tsx`
- **State**: `src/stores/sound.ts` (Zustand store)
- **UI**: Sound selector grid with volume sliders
- Users can select multiple sounds and adjust individual volumes in real-time

### 2. Audio Engine
- **Library**: Howler.js 2.2.4
- **Hook**: `src/hooks/use-sound.ts`
- Handles multi-track audio playback with fade transitions
- Supports volume normalization and control

### 3. Presets System
- **Store**: `src/stores/preset.ts`
- Save/load custom sound combinations
- Data persisted to `lunora-presets` in localStorage
- UUID-based preset identification

### 4. Built-in Tools
- **Pomodoro Timer**: `src/components/toolbox/pomodoro/`
- **Countdown Timer**: `src/components/toolbox/countdown/`
- **Breathing Exercise**: `src/components/modals/breathing/`
- **Notepad**: `src/components/toolbox/notepad/`
- **Todo List**: `src/components/toolbox/todo/`
- **Binaural Beats**: `src/components/modals/binaural/`
- **Isochronic Tones**: `src/components/modals/isochronic/`
- **Lofi Radio**: `src/components/modals/lofi/`

### 5. Share & Import
- **Component**: `src/components/modals/share-link/share-link.tsx`
- Generate shareable URLs containing sound selections
- Import shared soundscapes via URL parameters
- Self-hosted URL generation (no external dependencies)

### 6. Data Persistence
All user data is stored locally in the browser using localStorage with Zustand:
- `lunora-sounds` - Selected sounds and volumes
- `lunora-settings` - App settings (global volume, alarm volume)
- `lunora-presets` - Saved presets
- `lunora-notes` - Notepad content
- `lunora-todos` - Todo items

### 7. Keyboard Shortcuts
- **Library**: react-hotkeys-hook
- Configurable keyboard shortcuts for all major functions
- Shift+M: Toggle menu
- Shift+P: Presets
- Shift+S: Share
- And many more...

### 8. Responsive Design
- Mobile-first approach
- CSS modules for scoped styling
- Tailored for desktop and mobile experiences
- Touch-friendly interface

### 9. Progressive Web App (PWA)
- Installable on mobile/desktop
- Offline functionality via service workers
- App icons and splash screens
- Works without internet after initial load

### 10. Dark Mode
- System preference detection
- Persistent selection via hooks
- CSS variables for theming

---

## Development Commands

```bash
# Install dependencies
pnpm install

# Start development server (hot reload)
pnpm dev
# Runs on http://localhost:4321

# Build for production
pnpm build

# Preview production build
pnpm preview

# Format and lint code
pnpm format
pnpm lint
pnpm lint:fix

# Type checking
astro check
```

---

## Architecture Patterns

### Component Organization
- **Astro Components** (`.astro`): Static layout, pages, and server-side rendering
- **React Components** (`.tsx`): Interactive UI elements and state management
- **Client Directives**: `client:load`, `client:visible` to hydrate React on demand

### State Management
- Zustand stores for global state
- localStorage middleware for persistence
- Avoid prop drilling with context and stores

### Styling
- CSS Modules for component-scoped styles
- CSS custom properties for theming
- Nesting for organized selectors

### Performance Optimizations
- Code splitting via dynamic imports
- Image optimization
- Service worker caching (PWA)
- Lazy component loading with `client:visible`

---

## Audio File Organization

**Categories** (84+ sounds across these categories):
- Animals 🦁
- Binaural 🧠
- Nature 🌿
- Noise 🎙️
- Places 🏢
- Rain 🌧️
- Things 🔧
- Transport 🚗
- Urban 🏙️

Each sound is stored as a `.mp3` file in the corresponding category folder.

---

## Deployment

### Docker
```bash
docker run -d -p 8080:8080 lunora:latest
```

### Docker Compose
```bash
docker compose up -d
```

### Static Hosting (Vercel, Netlify, GitHub Pages)
```bash
pnpm build
# Deploy the 'dist/' folder
```

### Self-Hosted (Any HTTP Server)
```bash
pnpm build
# Serve the 'dist/' folder with your web server
```

---

## Browser Support
- Chrome/Edge 90+
- Firefox 88+
- Safari 14+
- Mobile browsers (iOS Safari, Chrome Mobile)

---

## License
MIT License - Free to use and modify for personal or commercial use.

---

## Summary
Lunora is a complete ambient sound application built with a modern, scalable tech stack. All data is stored locally for privacy, and the app can be deployed anywhere. The modular component structure makes it easy to extend with new features, and the comprehensive tooling ensures code quality.
