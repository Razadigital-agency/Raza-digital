# Raza Digital — Claude Rules & Project Notes

---

## 🧠 Claude Code Rules (Read This First)

### Stack — Always Use These
- **Framework:** Next.js 14 (App Router)
- **Language:** TypeScript — always, no plain JavaScript files
- **Styling:** Tailwind CSS — no custom CSS files unless absolutely necessary
- **Components:** React functional components only — no class components
- **Icons:** Lucide React (`lucide-react`)
- **Fonts:** Next.js font optimization (`next/font/google`)
- **Images:** Next.js `<Image />` component — never plain `<img>` tags

### Code Style Rules
- Always use TypeScript with proper types — no `any` unless truly unavoidable
- Always use `const` over `let` where possible
- Use arrow functions for components: `const Hero = () => { ... }`
- Use named exports for components, default export for pages
- File names: components use PascalCase (`HeroSection.tsx`), utilities use camelCase (`formatDate.ts`)
- Always add `'use client'` at the top of files that use hooks or browser APIs
- Keep components small and focused — split into smaller pieces if a file exceeds ~100 lines

### Tailwind Rules
- Use Tailwind utility classes directly — no custom CSS unless Tailwind can't do it
- Use the Raza Digital color tokens defined in `tailwind.config.ts`
- Mobile-first: write base styles for mobile, use `md:` and `lg:` for larger screens
- Prefer `gap-` over `margin` for spacing between flex/grid children

### File Structure — Always Follow This
```
raza-digital/
├── app/                    — Next.js App Router pages
│   ├── layout.tsx          — root layout
│   ├── page.tsx            — homepage
│   └── (routes)/           — other pages
├── components/
│   ├── ui/                 — small reusable UI pieces (Button, Card, etc.)
│   └── sections/           — full page sections (Hero, Services, etc.)
├── lib/                    — utilities and helpers
├── public/                 — static assets (images, icons)
├── types/                  — shared TypeScript types
└── CLAUDE.md               — this file
```

### What NOT To Do
- Don't use `pages/` directory — we use App Router only
- Don't use plain CSS modules or styled-components
- Don't use `var` — use `const` or `let`
- Don't create barrel `index.ts` files unless there are 3+ exports
- Don't install a library for something Tailwind or React can do natively
- Don't hardcode colors — use the Tailwind config tokens

---

## 🏢 About the Business

- **Business Name:** Raza Digital
- **Tagline:** Marketing, Design & Social Media for Local Businesses
- **Mission:** Help local businesses grow their revenue and foot traffic through websites, SEO, social media, and professional photography
- **Founders:** Edisa + partner (photographer/social media expert)
- **Contact Email:** contact@razadigital.com
- **Target Domain:** razadigital.com

## 🎨 Brand Identity

- **Primary Color:** Gold — `#FFD700` → Tailwind token: `brand-gold`
- **Background:** White — `#FFFFFF`
- **Text:** Black — `#000000`
- **Style:** Clean, bold, professional agency look
- **Vibe:** Confident, modern, trustworthy — not flashy

### Tailwind Color Tokens (add to `tailwind.config.ts`)
```ts
colors: {
  brand: {
    gold: '#FFD700',
    black: '#000000',
    white: '#FFFFFF',
  }
}
```

## 🛠 Services Offered
1. Website Design & Development
2. Search Engine Optimization (SEO)
3. Social Media Management
4. Professional Photography
5. Google Business Profile Setup
6. Promotions & Marketing Campaigns

## ✅ What's Been Built (v1 — HTML/CSS)
- Full single-page site: nav, hero, stats, services grid, about, testimonials, contact, footer
- Security headers via meta tags + `netlify.toml`

## 📋 What's Next (v2 — Next.js Rebuild)
- [ ] Scaffold Next.js 14 + TypeScript + Tailwind project
- [ ] Rebuild all sections as React components
- [ ] Add real contact form with email sending
- [ ] Add real photos from partner
- [ ] Set up blog for SEO
- [ ] Client portal (future)
- [ ] Deploy to Vercel or Netlify
- [ ] Buy and connect razadigital.com domain
- [ ] Set up Google Business Profile

## 🔧 Tools & Environment
- Git 2.54.0
- VS Code (latest)
- Node.js v26.1.0
- npm 11.13.0
- Claude Code v2.1.143

## 📝 Notes
- Testimonials are placeholder — replace with real client reviews when available
- Photos coming from partner — leave placeholder spots ready
- Keep performance in mind — Lighthouse score target: 90+
