# Product Requirements Document — Christine Le Noodle Shop Guide

## Client Brief

**Client:** Christine Le — owner of a noodle shop franchise.
**Purpose:** Website to promote and sell Christine's guide on opening a noodle shop franchise and offer paid consultation.

## Core Requirements
- Pages: Home, About, Guide Contents, Testimonials, Contact, Checkout
- Pricing tiers: Basic 999,000 VND (PDF); Premium 1,799,000 VND (PDF + 5 x 1-hr calls); VIP 2,499,000 VND (PDF + 5 calls + personalized support)
- Delivery: PDF download link sent via transactional email after purchase (guest checkout by email)
- Scheduling: Christine handles scheduling manually via email after purchase
- Payment: Momo merchant integration
- Hosting: Next.js app deployed on Vercel

## Testimonials
- "Before purchasing Christine's guide, I had no idea where to begin with opening a noodle restaurant. The guide broke the process down into clear, actionable steps and helped me understand everything from supplier selection to menu planning. It saved me countless hours of research." — David Tran, First-Time Restaurant Owner
- "Christine's advice was practical and easy to follow. The consultation calls gave me confidence in my business plan and helped me avoid several costly mistakes. I would highly recommend this guide to anyone considering opening a noodle shop." — Sarah Nguyen, Small Business Owner 
- "I was overwhelmed by the financial and operational aspects of starting a restaurant. Christine's guide provided a realistic roadmap and answered many questions I didn't even know I should be asking. The VIP support was especially valuable during the launch of my shop." — Michael Le, Noodle House Founder

## Branding (summary)
- Language: English (full)
- Color palette, fonts, and logo guidance: see belowe in "Brand Kit" section

## Technical Integrations
- Payment: Momo merchant API (server-side endpoint in Next.js)
- Email delivery: transactional email service (SendGrid / Mailgun) to send download links and receipts
- Hosting & deployment: Vercel (Next.js)

## Assets Needed
- Christine biography + credentials (provided)
- Guide PDF (finalized)
- Customer testimonials (user said available in a few hours)
- Brand photos (user will provide in a few hours) 

## Timeline
- Target launch: flexible. Suggested target: end of July 2026 (adjustable based on content readiness).

## Acceptance Criteria (minimum for launch)
- Public pages present and accurate (Home, About, Guide Contents, Contact)
- Purchase flow works with Momo and sends a downloadable PDF link by email
- Pricing tiers visible and selectable at checkout
- Christine receives purchaser contact details to schedule calls

## Next Steps
1. Finalize guide PDF and testimonials.
2. Provide brand assets or approve the provided brand kit in `brand/BRAND.md`.
3. Developer to scaffold Next.js site and implement Momo + email delivery.


 # Brand Kit — Christine Le Noodle Shop Guide

## Palette
- Burgundy (primary): #7B1E2D
- Gold (accent): #C79A2B
- Deep neutral (text): #1F1F1F
- Soft background: #F8F6F4

## Typography
- Heading: Playfair Display (serif) — friendly, premium feel
- Body: Inter or Open Sans (sans-serif) — modern, readable

## Logo guidance
- Deliverable: simple wordmark using Playfair Display with a small noodle/ramen bowl mark.
- Provide SVG and PNG exports (transparent background). If you want, we can generate a simple placeholder logo to iterate from.

## Buttons / CTAs
- Primary CTA: burgundy background + gold text, rounded 8px
- Secondary CTA: transparent border (burgundy) + burgundy text

## Imagery
- Use candid, high-quality photos of noodles, small shop interiors, owner interactions, and menu/supplier images.
- Suggested stock sources: Unsplash, Pexels, or local Vietnamese photography agencies for authentic scenes.

## File & asset checklist
- Logo: SVG + PNG (2 sizes)
- Hero photo (landscape, high-res)
- 6 supporting photos (interiors, menu items, Christine at work, suppliers)
- 3–5 customer testimonials (text + photo)

## Next steps for branding
1. I can generate a simple placeholder logo and example hero image suggestions if you want a starting point.
2. Once you approve palette and fonts, developer will apply them to the Next.js site styles.
