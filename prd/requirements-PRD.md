# Portfolio Site PRD — Requirements Specification

Theme: “A Journey to Myself” — the portfolio frames content as a thoughtful voyage through personal growth, experiences, and projects, guiding visitors like a travel companion.

## 1. Product Overview
- Purpose: Present profile, resume, and portfolio with a cohesive travel narrative (“A Journey to Myself”). Provide quick access to external profiles (GitHub, LinkedIn), authentication, and a “Hire Me” flow with interview scheduling.
- Form: Nuxt 3 (TypeScript) SPA suitable for static hosting with serverless email.

## 2. Goals and Success Metrics
- Narrative coherence: The travel metaphor remains consistent across page names, copy, and visuals.
- Clarity: Visitors can find portfolio, and external links within 2–3 clicks.
- Conversion: “Hire Me” form submission success rate; low drop-off.
- Accessibility: Keyboard navigation, visible focus, WCAG AA contrast.
- Performance: Initial load < 2s (desktop); responsive interactions.

## 3. Target Users and Personas
- Recruiters/Hiring managers looking to quickly assess experience and contact for interviews.
- Peers and collaborators reviewing projects and code repos.

## 4. Scope
- Must-have
  - Journey-themed navigation and copy: use travel terms for sections.
  - Country and city theme selection: user chooses a country and a city to adapt colors, imagery, and copy accents (e.g., KR/JP/US). Selection persists across sessions.
  - “Traveler Profile” (Profile): name, bio, skills, values.
  - "Projects" (Portfolio): project cards with features, screenshots, tech stack, links to demo/repo.
  - “Compass” (External Links): GitHub, LinkedIn, etc.
  - Authentication: Login/Logout (client-side MVP).
  - “Hire Me” (“Book an Interview”): form submission with schedule selection; triggers email.
- Nice-to-have
  - Interactive journey map or animated project showcase.
  - Travel stamp/badge visual motif for achievements.
  - i18n toggle (Korean/English) and dark mode.

### Supported Countries and Cities
- 미국 (USA)
  - 뉴욕 (New York)
  - 샌프란시스코 (San Francisco)
- 일본 (Japan)
  - 도쿄 (Tokyo)

## 5. User Stories
- “As a visitor, I want a guided journey through profile and projects to quickly evaluate the candidate.”
- “As a visitor, I want a visible compass to open GitHub and LinkedIn directly.”
 - “As a visitor, I want to switch country themes to experience different visual styles and copy accents.”
 - “As a visitor, I want to choose a city within the selected country and see city-specific accents and imagery while keeping content meaning consistent.”
- “As a recruiter, I want to book an interview and send an email confirmation.”
- “As a user, I want login/logout for future admin features.”

## 6. Functional Requirements
- Content guidelines
  - Use journey-themed terms consistently: Traveler Profile, Projects, Compass, Book an Interview.
  - Tone: a helpful and inviting travel guide; avoid jargon; concise.
- Country & City themes
  - Provide selectors (header or settings) for country and city.
  - Each country/city defines a palette, accent imagery (e.g., stamps), and optional copy accent words; content meaning remains identical across themes.
  - Persist selection (LocalStorage or cookie) and apply on first load.
- Profile
  - Displays personal info, skills, values, and external links (Compass).
- 
  - 
- Portfolio (Projects)
  - Project cards with features, screenshots, tech stack, and links.
- Authentication
  - Simple login; LocalStorage-based session for MVP.
  - Logout clears session; header/nav reflects auth state.
- Hire Me (Book an Interview)
  - Form fields: name, company, email, message, schedule (date/time; timezone awareness).
  - Submits to API; sends email; returns success/failure with feedback.
  - Recipient: all Hire Me requests are emailed to `noah8.technologies@proton.me`.

## 7. Non-functional Requirements
- Accessibility: Focus states, semantic HTML, contrast.
- Performance: Lazy-load images, minimal blocking scripts.
- Browser support: Latest Chrome/Firefox/Safari (last 2 versions).
- Maintainability: Modular components and composables.

## 8. Constraints and Assumptions
- Serverless email via SMTP/provider configurable via env.
- MVP uses client-side auth; can upgrade later.
- Images and icons use travel motif; ensure licensing and performance.

## 9. Risks and Mitigations
- Email deliverability: Use verified SMTP/provider; fallback to console logging in dev.
- Schedule timezone issues: Use ISO dates and display local timezone.

## 10. Release Checklist
- [ ] Journey-themed copy and labels are consistent
- [ ] Country and city selector works and persists selection
- [ ] Profile/Projects/Compass pages implemented
- [ ] External links verified (GitHub/LinkedIn)
- [ ] Login/logout flows work; UI reflects state
- [ ] Hire Me form validates inputs, schedules interview, sends email
- [ ] Accessibility and performance checks pass