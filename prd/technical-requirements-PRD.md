# Technical Requirements Specification — Portfolio Site (Theme: “A Journey to Myself”)

## 1. Architecture Overview
- Nuxt 3 (TypeScript) SPA with server routes (Nitro) for email sending.
- Rendering: Journey-themed component-based UI: Hero (Home), Projects (Portfolio grid), Compass (External links), InterviewForm (Hire Me).
- State: Composables for auth session (`useAuth`), schedule and form state; LocalStorage for MVP auth.
- Storage: Env-configured SMTP credentials or provider; dev fallback to console.
 - Theming: Country-based theme system using design tokens (CSS variables) and asset packs.
 - City overlays: Selected city applies an overlay of palette/assets/copy accents on top of the chosen country theme.

## 2. Tech Stack
- TypeScript, Nuxt 3 (Vue 3, Vite), Nitro server routes.
- Optional: Nodemailer for SMTP email.
- Node.js >= 18.

## 3. Module Structure
- `pages/`: `index` (Hero), `profile` (Traveler Profile), `projects` (Portfolio), `login`, `hire`.
- `components/`: `HeroBanner`, `ProjectCard`, `CompassBar`, `HeaderNav`.
- `composables/`: `useAuth`, `useSchedule`, `usePortfolio`.
- `server/api/`: `hire.post.ts` for email dispatch.
 - `config/`: `themes.ts` (static map of country themes) or runtime config.

## 4. Data Model (Examples)
- `AuthSession`: `{ isAuthenticated: boolean, user?: { name?: string, email?: string } }`.
- `HireRequest`: `{ name: string, company?: string, email: string, message?: string, scheduleISO: string }`.
- `PortfolioItem`: `{ title: string, description: string, features?: string[], screenshots?: string[], stack: string[], links: { demo?: string, repo?: string } }`.
 - `ThemeConfig`: `{ id: string, name: string, palette: { primary: string, accent: string, bg: string, text: string }, assets?: { stamps?: string[], hero?: string }, copy?: { accentWords?: Record<string, string> } }`.
 - `CityConfig`: `{ id: string, name: string, paletteOverlay?: Partial<ThemeConfig['palette']>, assets?: { stamps?: string[], hero?: string }, copy?: { accentWords?: Record<string, string> } }`.

## 5. Flows
- Login: client-side validation; set token/session in LocalStorage; `logout()` clears.
- Hire Me (Book an Interview): form validation; POST `/api/hire`; server sends email or logs in dev; schedule picker stores ISO datetime.
- Navigation: Header nav reflects journey sections; compass exposes external links.
 - Theme selection: User chooses a country in header/settings; app sets `data-theme` on `html` and injects CSS variables from `ThemeConfig`; selection persisted (LocalStorage/cookie) and applied at startup.
 - City selection: Within the chosen country, user selects a city; app sets `data-city` on `html` and overlays CSS variables/assets from `CityConfig`; selection persisted and applied at startup.

## 6. Validation & Accessibility
- Validate required fields (email format, date/time presence).
- Semantic HTML, labels, focus management, contrast.
- Thematic imagery includes `alt` text describing the metaphor.
 - Ensure theme contrast (AA) per country palette; avoid color-only meaning.

## 7. Performance Targets
- Lazy-load heavy assets; avoid unnecessary reactivity; code-splitting.
- Optimize images (souvenirs/screenshots); prefer modern formats (WebP/AVIF).
 - Defer loading country-specific asset packs until selected (or load default only).
 - Defer loading city-specific asset packs until the city is selected.

## 8. Browser Support
- Latest Chrome/Firefox/Safari (last 2 versions); responsive layout.

## 9. Deployment
- Static hosting with serverless support (Netlify/Vercel). Configure env: `SMTP_HOST`, `SMTP_USER`, `SMTP_PASS`, `HIRE_TO_EMAIL`.
- SEO: Set meaningful meta titles/descriptions with journey theme; Open Graph images.

## 9.1 Runtime Config
- Environment variables
  - `SMTP_HOST`: SMTP server host (e.g., Proton/SendGrid provider)
  - `SMTP_USER`: SMTP username
  - `SMTP_PASS`: SMTP password or token
  - `HIRE_TO_EMAIL`: recipient for “Hire Me” requests — `noah8.technologies@proton.me`
   - `DEFAULT_COUNTRY_THEME`: default theme id (e.g., `kr`)
   - `AVAILABLE_COUNTRY_THEMES`: comma-separated ids (e.g., `kr,jp,us`)
   - `DEFAULT_CITY`: default city id within the default country (e.g., `seoul`)
- Notes
  - In development, if SMTP is not configured, log the payload to console and skip sending.
  - Keep secrets out of source control; use platform env config.

## 10. Logging/Error Handling
- Server route returns structured errors; client shows toast/messages.

## 11. Security/Privacy
- Sanitize inputs; rate-limit hire endpoint if publicly exposed (future).

## Appendix A — Supported Countries and Cities
- USA (`us`): New York, San Francisco
- Japan (`jp`): Tokyo