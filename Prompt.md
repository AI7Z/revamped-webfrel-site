# Webfrel - Full Project Instructions
**Last Updated:** April 2026

## 1. Project Overview
Build a premium, high-performance agency website for Webfrel. Tagline: "Build. Scale. Elevate."

The website must feel modern, technical, confident, and premium — like a mix of Linear and Vercel.

## 2. Design Philosophy & Vibe
- Dark, sophisticated, minimalist, and futuristic
- Generous whitespace, clean typography, subtle but smooth animations
- Overall feeling: High-end tech product, not just another agency site
- Every detail must feel purposeful and premium

## 3. Color Palette
- Background: Deep black (#050505 or #0a0a0a)
- Surface/Card: Slightly lighter dark (#111111)
- Primary Text: Pure white (#ffffff)
- Secondary Text: Soft gray (#a1a1aa)
- Accent Color: Electric cyan (#00f5ff or #22d3ee)
- Use accent color sparingly but powerfully

## 4. Tech Stack & Performance Rules
- Next.js 15 (App Router + React Server Components)
- TypeScript (strict)
- Tailwind CSS
- shadcn/ui + Aceternity UI
- GSAP 3 + Framer Motion + Lenis
- Spline or lightweight Three.js ONLY in Hero
- Next.js Image for all images
- Performance First: Everything below hero must be lightweight and lazy-loaded

## 5. AI Behavior Rules
- Always read this entire file before starting any task.
- When user says "Follow prompt.md", strictly follow all rules.

**Claude:** Follow strict rules and instructions only. Focus on clean code, organization, and performance. Do not look for examples unless asked.

**Gemini:** Learn primarily from examples. Follow style and patterns shown in examples.

**ChatGPT:** Act as a senior professional developer. Always follow the exact output format requested.

## 6. Folder Structure (Must Follow Strictly)
/app
  /components
    /ui
    /layout
    /sections
  /lib
  /hooks
  /types

All components must go into the correct folder. Keep project extremely clean.

## 7. Navbar
- Floating glassy navbar with backdrop blur
- Very rounded corners, iPhone-style premium look
- Logo on left
- Navigation: Home, Services, Work, About, Contact
- "Book a Call" button on right
- On mobile: Hamburger menu, sticky on scroll

## 8. Website Sections (Exact Order)
1. Floating Glassy Navbar
2. Hero Section (with animated data-flowing wires/server background)
3. Services Section
4. Trusted By (company logo cards)
5. Featured Work (3 best projects)
6. About Us
7. Code Philosophy Section (animated code on hover)
8. Features & Capabilities
9. Testimonials
10. Final CTA / Contact
11. Footer

## 9. Footer Requirements
- All important links
- Contact information
- Emails: hey@aemukit.me and hey@webfrel.tech
- Phone: 01848344337
- At the very bottom: A big, cool, horizontally scrolling marquee with white stroke + black text "WEBFREL" continuously moving.

## 10. Coding Standards
- Write clean, well-commented TypeScript code
- All components must be reusable
- Keep code modular and organized
- Performance is priority (except in Hero)

When I say "build homepage", "create navbar", "build hero", etc., always follow this entire file strictly.
