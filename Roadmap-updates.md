## Executive Summary

This canvas documents the complete implementation journey for the UXPS project. Each phase represents a discrete milestone with clear UX rationale and documented architectural trade-offs. The three-column structure enables stakeholders to understand not just *what* was built, but *why* specific decisions were made.

### Core Design Principles

- **Accessibility-First:** WCAG AA compliance, Lighthouse 100 target, keyboard navigation, screen reader support
- **Performance:** ~250KB bundle target, lazy loading, code splitting, image optimization
- **Content/Code Separation:** Designers edit content files, not JSX components
- **Theme-First:** No hardcoded values; all styling flows from design tokens

---

## Implementation Phases

| Phase | Description | UX Justification | Compromises & Decisions |
|-------|-------------|------------------|------------------------|
| **Phase 0** — Project Bootstrap & Tooling | Initialize Vite + React project with all dependencies, ESLint/Prettier config, folder structure matching architecture spec, and deployment configs (vercel.json, _redirects, netlify.toml). | JavaScript over TypeScript lowers barrier for UX designers who are the target users. Consistent tooling prevents "works on my machine" issues. Deployment configs ensure SPA routing works on refresh (prevents 404 errors that frustrate users). | Chose JS over TS for lower barrier to entry. Added deployment configs early to prevent SPA routing issues. ESLint jsx-a11y plugin enforces accessibility from day one. |
| **Phase 1** — Core App Shell & Routing | Create Layout, Header, Footer components with React Router wiring. Establish semantic HTML structure with skip links, main content region, and navigation landmarks. | Consistent page chrome (header → main → footer) establishes predictable navigation. Skip links meet WCAG 2.4.1 for keyboard users. Semantic landmarks help screen reader users understand page structure. | Skip link implementation uses focus/blur events for show/hide rather than CSS-only solution (better browser support). Header uses inline styles temporarily—theme system comes in Phase 3. |
| **Phase 2** — Config & Content Skeleton | Establish site.config.js for section toggles, navigation.js for nav items, and content files (personal.js, experience.js, education.js, skills.js). Create case study folder structure with summary.js and detail.js separation. | Content/code separation means designers edit JSON-like files, not JSX. Summary/detail split enables lazy loading for performance. Config-driven sections allow toggling without code changes. | Split summary.js from detail.js specifically for code-splitting (47% bundle reduction). Content files use .js exports (not .json) to match existing patterns and allow future computed values. |
| **Phase 3** — Theme System & Design Tokens | Implement MUI theme with design tokens (colors, spacing, typography, shadows). Create component wrappers (AppButton, AppCard, AppTypography, AppSection) that enforce token usage. | Theme tokens ensure visual consistency—designers change one value, entire site updates. Component wrappers prevent developers from bypassing design system. WCAG AA contrast ratios baked into palette. | Component wrapper pattern adds abstraction layer but prevents hardcoded values. Chose MUI over custom components for built-in accessibility. Font loading uses font-display: swap to prevent FOUT. |
| **Phase 4** — Hero Section | Build responsive Hero with two-column layout (60/40 desktop), profile image, heading hierarchy, CTAs, and social links. Mobile stacks to single column with image below text. | F-pattern layout places name/role in primary scanning area. 60/40 split gives text prominence over image. Touch targets ≥44px on mobile. Heading hierarchy (h1 for name) helps screen readers. | Image below text on mobile (not above) to keep name visible without scrolling. CTAs use contained + outlined variants for clear visual hierarchy. Social icons include aria-labels. |
| **Phase 5** — Case Study Grid | Create WorkSection with CaseStudyCard components. Responsive grid: 1 column (mobile) → 2 columns (tablet) → 3 columns (desktop). Cards include thumbnail, title, summary (3-line clamp), tags. | Progressive disclosure—grid shows summaries, detail pages show full content. 16:9 thumbnails create visual rhythm. 3-line clamp ensures consistent card heights. Tags enable quick project categorization. | Loads only summary data (not detail.js) to keep main bundle small. Hover states add subtle lift for affordance. Cards are keyboard-focusable as required by WCAG. |
| **Phase 6** — Case Study Detail Page | Build dynamic route (/case-studies/:slug) with lazy-loaded detail content. Two-column layout on desktop (content + sticky sidebar). Sections: problem, context, process, outcomes. | Lazy loading detail.js improves initial page load (FCP < 2s target). Sticky sidebar provides orientation in long-form content. Clear section structure matches recruiter mental model for evaluating projects. | Dynamic import with error boundary handles missing files gracefully. Loading skeleton prevents layout shift. Heading hierarchy maintained (h1 → h2 → h3) for screen reader navigation. |
| **Phase 7** — About Section | Create AboutSection with bio paragraphs and grouped skills display. Optional profile image. Responsive layout with skills reflowing on smaller screens. | Skills grouping (UX, Systems, Tools) helps recruiters quickly assess fit. Bio provides personality beyond bullet points. Progressive disclosure—summary on home, depth in About. | Skills use simple list display (not progress bars) to avoid misleading quantification. Profile image optional to reduce cognitive load if already shown in Hero. |
| **Phase 8** — Resume Section (Tabbed) | Build ResumeView with tabbed interface (Summary, Skills, Experience, Projects, Education). Timeline component for experience. Collapsible sections. PDF download link. | Tabs reduce cognitive load by chunking information. Timeline shows career progression at a glance. Collapsible sections enable drill-down without overwhelming. PDF download serves recruiter workflow. | Tab interface follows WAI-ARIA Authoring Practices (arrow key navigation). Print CSS auto-expands all sections. Timeline uses semantic ordered list under the hood. |
| **Phase 9** — Contact Section | Create ContactSection with email, LinkedIn, GitHub links. Optional contact form with client-side validation, success/error states, and aria-live announcements. | Multiple contact options accommodate recruiter preferences. Form validation prevents frustration from submission errors. aria-live announces errors to screen reader users without page refresh. | Form is optional (links-only acceptable for v1). Client-side validation only—no backend required. Error messages use role="alert" for immediate screen reader announcement. |
| **Phase 10** — Contextual Project Branding | Implement useContextualTheme hook that morphs site colors based on case study brand.primaryColor. CSS variables enable synchronous updates without React re-render flash. | Contextual branding creates memorable, immersive experience for each project. Shows attention to detail and design sensibility. Differentiates portfolio from generic templates. | CSS variables (not React state) for synchronous updates—prevents color flash on route change. Colors reset on navigation away. Transition timing (0.3s) feels smooth without being slow. |
| **Phase 11** — Access Gate (Casual Privacy) | Build AccessGateModal for password-protected case studies. SHA-256 hashing (not plaintext). Explicit security disclaimer: "This is casual privacy, not security." | Access Gate provides professional courtesy for confidential work without claiming false security. Disclaimer sets honest expectations. Password hint helps legitimate users without exposing password. | Renamed from "NDA Vault" to honest "Access Gate" branding. Client-side only (content still downloads). Security disclaimer is mandatory in UI. Hash stored in config, never plaintext. |
| **Phase 12** — Before/After Slider | Integrate react-compare-image for interactive design comparisons in case study outcomes. Touch-friendly, keyboard accessible (arrow keys), with descriptive labels. | Visual comparison is more compelling than written description for design changes. Interactive element increases engagement. Demonstrates measurable impact of design decisions. | Library choice (react-compare-image ~5KB) over custom implementation for reliability. Keyboard accessibility added via arrow key handlers. Labels ("Before"/"After") visible for context. |
| **Phase 13** — Print-Perfect Resume | Create print.css that produces clean one-page PDF from Cmd+P. Hides navigation, expands all collapsible sections, optimizes typography for print. | Recruiters often print or PDF resumes for review/sharing. One-page constraint forces prioritization. Grayscale-friendly design ensures readability on B&W printers. | Hide tabs in print (show all content). Convert colors to grayscale-friendly values. page-break-inside: avoid keeps sections together. Font size 11pt for density. |
| **Phase 14** — Accessibility Audit & Polish | Lighthouse Accessibility score: 100 (non-negotiable). Full keyboard navigation audit. Screen reader testing (VoiceOver/NVDA). Color contrast verification. Focus indicator styling. | Accessibility is not optional—it's professional competence for UX designers. Lighthouse 100 demonstrates commitment to inclusive design. Portfolio itself becomes proof of accessibility skills. | Focus indicators use theme primary color (not browser default) for brand consistency while meeting 3:1 contrast. All icon buttons have aria-labels. Skip link always first focusable element. |
| **Phase 15** — Motion System | Framer Motion integration with primitives (FadeIn, SlideUpOnScroll, StaggerList). usePrefersReducedMotion hook respects user preference. Motion tokens for consistent timing. | Subtle animation adds polish and perceived quality. Respecting prefers-reduced-motion is accessibility requirement. Consistent timing (from tokens) creates cohesive feel. | Durations in seconds (Framer native) not ms. Bundle impact (~30-40KB) accepted as temporary overhead. Motion primitives use display: contents to avoid layout regression. MotionErrorBoundary for graceful degradation. |
| **Phase 16** — Hybrid Bubble Masonry | CSS Grid with deterministic vertical offsets for organic visual interest. Pattern: [none, small, none, medium] applied via modulo. Preserves DOM order for accessibility. | Visual interest without sacrificing accessibility. True masonry (CSS columns) breaks screen reader order—hybrid approach preserves keyboard tab sequence. Organic feel differentiates from rigid grids. | Rejected true CSS columns masonry (breaks reading order). Deterministic offset pattern ensures predictable behavior regardless of card count. Column spanning skipped to reduce complexity. |
| **Phase 17** — Resume Lumen Timeline | LinkedIn-style multi-role grouping under companies. Vertical spine ("Lumen Path") with crescent node markers. Expand/collapse with AnimatePresence. Current roles filled, past roles outlined. | Company grouping shows career narrative, not just job list. Visual spine creates scannable timeline. Expand/collapse reduces initial cognitive load while allowing drill-down. Current role prominence guides attention. | Mobile keeps spine (compressed, not hidden) for visual continuity. Default expansion logic: current role(s) expanded, or most recent if none current. Print auto-expands all, converts spine to grayscale. |

---
# Future Phases 

| Phase | Description | UX Justification | New or Enhancement |
|-------|-------------|------------------|-------------------|
| **Phase 19** — Social Links Configuration | Schema-driven social links module supporting 10 platforms (LinkedIn, GitHub, Dribbble, Behance, Medium, X, YouTube, Reddit, Instagram, Website) with flexible visibility per location (hero, footer, contact, resume). | Expanded platform coverage meets diverse professional presence needs. Location-based visibility reduces clutter while maintaining discoverability. Consistent component across locations reduces cognitive load. | **Enhancement.** Replaces hardcoded social links with configurable system. Adds 6 new platforms. Curated icon map preserves bundle size (~3KB vs 150KB). |
| **Phase 20** — Testimonials Section | Schema-driven testimonials with quote, author, role, company, and optional photo. Responsive grid layout (1 → 2 → 3 columns) with optional carousel for many testimonials. | Social proof boosts credibility and conversion. Quotes from colleagues/clients build trust faster than self-description. Scannable format respects recruiter time constraints. | **New.** Addresses "Should Have" gap from LinkedIn feedback. Schema pattern matches Phase 18/19 for consistency. |
| **Phase 21** — Project Search & Filter | Client-side search by title, summary, tags. Filter by category, year, or type. URL state persistence for shareable filtered views. Clear filters button and result count display. | Essential for portfolios with large or diverse project collections. Reduces time-to-find for recruiters seeking specific skills. URL persistence enables sharing filtered views with hiring managers. | **New.** Addresses "Should Have" gap. No backend required—filters existing CASE_STUDIES array. Debounced search (300ms) for performance. |
| **Phase 22** — Fun/Side Projects | Lightweight project variant for hackathons, experiments, and personal tools. Optional "experimental" badge. Separate route or integrated into main grid with type filter. | Shows personality and passion beyond professional work. Demonstrates curiosity and continuous learning. Differentiates from purely transactional portfolios. | **New.** Addresses "Could Have" gap. Reuses case study patterns with lighter visual treatment. Optional—can be enabled via config. |
| **Phase 23** — Analytics Integration | Privacy-focused analytics via Plausible (preferred) or Fathom. Track page views, project views, CTA clicks. Optional custom events for key interactions. | Enables data-driven iteration on portfolio effectiveness. Understanding visitor behavior informs content prioritization. Privacy-first approach respects user trust. | **New.** Addresses "Could Have" gap. Single script tag integration. GDPR-compliant options prioritized over GA4. |
| **Phase 24** — Sitemap Generation | Automated sitemap.xml generation at build time. Includes all routes: home, about, resume, projects, dynamic case studies. Companion robots.txt configuration. | Ensures all pages are indexed by search engines. Improves SEO without manual maintenance. Essential for discoverability in competitive job market. | **New.** Addresses "Could Have" gap. Vite plugin or npm script runs on build. Zero ongoing maintenance. |

---

## Phase Groupings

| Group | Phases | Focus |
|-------|--------|-------|
| **Foundation** | 0–2 | Bootstrap, shell, content structure |
| **Core Features** | 3–9 | Theme, sections, resume |
| **Differentiators** | 10–14 | Branding, access gate, print, audit |
| **Polish & Innovation** | 15–17 | Motion, masonry, timeline |

---

## Key Architectural Patterns

### Accessibility-First
- WCAG AA minimum (4.5:1 contrast, keyboard navigation, screen reader support)
- Skip links, aria-labels, semantic HTML, focus indicators
- `prefers-reduced-motion` respect throughout

### Performance
- Summary/detail split for code splitting
- Lazy loading (images, case study details)
- Bundle size monitoring (~250KB target, Framer Motion accepted as exception)

### Maintainability
- Content/code separation (JS exports, no JSX in content)
- Theme tokens (no hardcoded values)
- Component wrappers (no raw library imports in features)

### Responsiveness
- Mobile-first approach
- Breakpoints: xs (320px), sm (600px), md (960px), lg (1280px)
- Touch targets ≥44px on mobile

---

