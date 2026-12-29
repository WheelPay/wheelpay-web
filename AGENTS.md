# wheelpay.com guide

WheelPay marketing site, plus a private booking page. Next.js 16 + Tailwind 4 + Framer Motion, on Vercel. No test suite.
`README.md` covers the booking page setup. Keep this file short: rules and a map only, and replace outdated lines.

**This repository is public.** Never put keys, personal email addresses, private links or internal company details in code, docs or commit messages.

## Before you change anything

- **Pushing `main` publishes the live site.** Work on a branch, check the Vercel preview, and ask Nathan before merging.
- Before calling it done: `npm run lint`, `npm run build`, and look at the page in a browser, including phone width.
- Don't change DNS from here. Ask first: the domain serves more than this site.

## Commands

- `npm run dev`: local site
- `npm run build`: production build
- `npm run lint`: one known error, in `BookingClient.tsx` (`set-state-in-effect`)

## Where things are

| What | Where |
|---|---|
| Homepage section order | `app/page.tsx` |
| Sections, header, footer | `app/components/` |
| Pricing comparison | `app/components/CostComparison.tsx` |
| Contact form | `app/components/ContactForm.tsx`; opens the visitor's email app, nothing is sent from the site |
| Terms, account deletion | `app/termsandconditions/`, `app/accountdeletion/` |
| Private booking page | `app/partner-booking/`, `app/api/booking/`, `lib/` |
| Redirects and security headers | `next.config.ts` |
| Site-wide title, description, search data | `app/layout.tsx` |
| Search engine files | `app/sitemap.ts`, `app/robots.ts` |
| Colors | `app/globals.css` |
| App screenshots used on the site | `public/app/` |

## Rules that are easy to break

- **Keep `/termsandconditions` and `/accountdeletion` at exactly those addresses, all lowercase.** The mobile app and the app store listing link to them. Their text is legal copy: don't reword it unless asked.
- **Keep the old-address redirects** in `next.config.ts`. Search results still point to them.
- **Competitor prices** need the company's own page as the source, or a footnote saying otherwise (as Zen Planner has). If a cost isn't published, label it "Hidden" or "Unknown". Rows stay sorted by yearly total, based on $20,000 a month in card payments.
- **Booking page:** stays unlisted (`noindex`, blocked in `robots.ts`). A booking creates a real calendar event and emails people, so don't submit test bookings without asking. If `BOOKING_ACCESS_KEY` changes, redeploy, because the `/book` redirect is set at build time.
- **SVGs loaded as images ignore page colors.** Set the color inside the SVG file; `currentColor` turns black.
- **Screenshots:** crop out the red DEBUG ribbon, and ask before showing anyone's email address.
- **New public page:** add it to `app/sitemap.ts` and give it its own title, description and `alternates.canonical`. Without that last one it inherits the homepage's address.
- Colors: navy `#021e3b`, green `#009e4f`, bright green `#00de72`. Use the names in `globals.css`.
