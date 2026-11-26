# Verdant Capital Partners: Investment Landing Page

A landing page for a fictional investment company, "Verdant Capital Partners". It's a weekend hobby project to show off frontend skills.

## Sections

Hero, About, Approach, CEO, Vision, What We Do, Stats, Testimonials and Contact, with scroll-triggered animations. The Contact form posts to Formspree.

The `/login` and `/register` pages are UI only. There is no backend or authentication.

## Tech stack

Vite 5, React 18, TypeScript, Tailwind CSS 3, shadcn/ui, React Router, Framer Motion, Embla carousel, Recharts. Tests use Vitest.

## Getting started

```bash
npm install
npm run dev
npm run build
npm run preview
npm test
```

## Project structure

```
src/
  components/landing/   one component per page section
  pages/                Index, Login, Register, NotFound
  hooks/                useScrollAnimation, use-mobile, use-toast
```
