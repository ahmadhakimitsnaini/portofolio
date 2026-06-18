# Product Requirements Document (PRD)
**Project:** Personal Portfolio Website
**Document Owner:** Senior Product Manager & Lead UX Researcher

---

## 1. EXECUTIVE SUMMARY

### Product Vision & Mission
**Vision:** To create a visually striking, highly performant digital identity that showcases engineering competence, design sensibility, and problem-solving skills.
**Mission:** Build a modern, dark-mode Single Page Application (SPA) that acts as a comprehensive interactive resume. The website will guide recruiters and engineering managers through my technical journey, core competencies, and standout projects, culminating in a clear call-to-action to connect.

### Key Success Metrics (KPIs)
*   **Engagement:** Average time on page exceeding 2 minutes; Bounce rate < 40%.
*   **Performance:** 95+ scores across all Google Lighthouse categories (Performance, Accessibility, Best Practices, SEO).
*   **Conversion:** High click-through rate (CTR) on "Download Resume" and "Contact/Email" buttons.
*   **Interaction:** > 15% Click-Through Rate (CTR) on project case study outbound links (GitHub/Live Demo).

---

## 2. USER PERSONAS & EMPATHY MAPPING

### Persona 1: Sarah, The Technical Recruiter
*   **Profile:** Fast-paced, reviews dozens of portfolios daily, has a checklist of technical requirements.
*   **Pain Points:** Sifting through generic templates; struggling to find the actual tech stack used or links to source code.
*   **Needs & Goals:** Fast scannability, clear tech tags, immediate access to GitHub/Live links, and a frictionless way to download a resume.
*   **Empathy Map:** *Thinks* "Does this developer actually know Next.js?", *Feels* fatigued by slow websites, *Does* Command+F for specific frameworks.

### Persona 2: David, The Engineering Manager
*   **Profile:** Technical leader looking to hire a capable developer who writes clean code and understands product needs.
*   **Pain Points:** Portfolios that only show UI without explaining the technical challenges solved or architecture.
*   **Needs & Goals:** Wants to see problem-solving skills, code quality (via GitHub links), and a clear understanding of best practices.
*   **Empathy Map:** *Thinks* "How did they optimize this app's performance?", *Feels* skeptical of purely flashy sites without substance, *Does* click through to GitHub to read the actual commits and code structure.

---

## 3. USER JOURNEY & INFORMATION ARCHITECTURE

### Section Flow (Top to Bottom)
1.  **Hero Section:** Hook, Value Prop, and Primary CTAs (Resume & Contact).
2.  **About Me & Tech Stack:** Establishing background, skills, and capability.
3.  **Project Showcase:** Providing proof of execution and problem-solving.
4.  **Micro-Delight / Personal Branding:** Humanizing the profile (hobbies, interests).
5.  **Contact & Socials:** The conversion point for networking or hiring.
6.  **Footer:** Copyright and secondary links.

### Reading Flow Implementation
*   **Z-Pattern:** Utilized in the Hero section and alternating Project Showcase rows. The eye naturally moves across the headline, down to the visual/avatar, and across to the CTAs.
*   **F-Pattern:** Utilized for text-heavy areas (About Me, Tech Stack lists) to accommodate users who scan vertically down the left side and read across when a keyword catches their eye.

---

## 4. CORE FEATURES & FUNCTIONAL REQUIREMENTS

### A. Hero Section
*   **Visuals:** High-quality, moody avatar or Memoji with subtle ambient lighting.
*   **Value Prop:** Magnetic, outcome-driven headline (e.g., *"Building high-performance digital experiences with clean code and great design."*).
*   **CTAs:** 
    *   Primary (Solid vibrant color): "Download Resume" (PDF link).
    *   Secondary (Ghost button): "Get in Touch" (anchors to Contact section) or "GitHub".

### B. About Me & Tech Stack
*   **Summary:** Concise 2-paragraph professional bio balancing technical expertise with product-minded thinking.
*   **Tech Stack:** Categorized visually (Frontend, Backend, UI/UX, Infrastructure) using scrolling marquees or crisp bento-box grids. Ensure logos/icons are clear in dark mode.

### C. Project Showcase
*   **Layout:** Alternating card-based layout or a sleek masonry grid.
*   **Requirements per Project:**
    *   High-res mockup/screenshot (with hover zoom effect).
    *   Pill tags for the Tech Stack.
    *   **Technical Highlights:** Bullet points focusing on challenges solved (e.g., *"Implemented caching strategy that reduced load time by 40%."*).
    *   Links: "Live Demo" and "Source Code" (GitHub).

### D. Micro-Delight Section
*   **Concept:** A small, interactive element to humanize the profile and serve as an icebreaker in interviews.
*   **Execution:** A static "Offline Mode" card showcasing favorite games, hobbies, or current reads with subtle hover animations.

### E. Contact Section
*   **The Pitch:** A friendly closing statement inviting recruiters or peers to connect for opportunities or tech discussions.
*   **Functionality:** A clean, minimalist contact form (using services like Formspree or EmailJS) OR a direct, stylized `mailto:` link.
*   **Social Proof:** Links to LinkedIn, GitHub, X (Twitter), or tech blogs (Dev.to/Medium).

---

## 5. UI/UX & ACCESSIBILITY GUIDELINES

### Responsive Design & Interaction
*   **Mobile-First:** Ensure the SPA is flawlessly functional on mobile devices before scaling to tablet and desktop.
*   **Touch Targets (Fitts's Law):** All interactive elements (buttons, links, carousel controls) must have a minimum touch target size of 44x44px. Adequate spacing must be maintained to prevent accidental clicks.

### Color & Contrast (WCAG Compliance)
*   **Theme:** Premium Dark Mode.
*   **Backgrounds:** Deep, rich darks (e.g., #0A0A0A, #121212) rather than pure black.
*   **Text:** High legibility off-whites (e.g., #EDEDED, #A1A1AA for secondary text).
*   **Contrast:** Ensure a contrast ratio of at least 4.5:1 for normal text and 3:1 for large text.
*   **Accents:** Use a vibrant, saturated accent color (e.g., Electric Purple or Neon Blue) sparingly for CTAs and hover states.

### Animation Rules
*   **Philosophy:** Animations should feel purposeful, not distracting.
*   **Implementations:**
    *   Subtle fade-in and slide-up reveals triggered on scroll.
    *   Micro-interactions on hover (e.g., slight button scaling, border glows).
    *   **Accessibility:** Respect the `prefers-reduced-motion` CSS media query. If a user has this enabled, disable all parallax and heavy transitions, defaulting to simple opacity fades.

---

## 6. TECHNICAL REQUIREMENTS & STACK PROPOSAL

*   **Framework:** Next.js (App Router) for optimal SEO, fast server-side rendering, and easy routing.
*   **Styling:** Tailwind CSS for rapid, maintainable styling and easy dark mode implementation.
*   **Animations:** Framer Motion (or GSAP) for complex, buttery-smooth scroll animations and layout transitions.
*   **Components:** Radix UI or Shadcn-UI for accessible, unstyled component primitives.
*   **Hosting & CI/CD:** Vercel. Automatic deployments on Git push.
*   **Performance:** Utilize `next/image` for automatic image optimization and WebP delivery. Lazy load heavy components below the fold.
*   **Analytics:** Plausible Analytics or Vercel Web Analytics for privacy-friendly tracking.

---

## 7. FUTURE SCOPE (V2.0)

*   **Headless CMS Integration:** Implement Sanity or Supabase to allow dynamic uploading of new projects without code changes.
*   **Technical Blog:** An MDX-powered blog section to share tutorials and thought leadership, driving organic inbound traffic.
*   **Guestbook / Comments:** A simple database integration (e.g., Firebase or Supabase) where visitors can leave a quick note.
