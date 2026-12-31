# Ansar Martial Arts — ITF Taekwon-Do Website

Mobile-first Next.js, TypeScript, and Tailwind CSS website for **Ansar Martial Arts** (Taman Permata, Ampang), led by **Sabum Mohd Ihsan Bin Jamil (4th Dan)**.

## Features

- **8 Pages**:
  1. `/` — Home (hero with trial booking CTA, training benefits, class highlight, tenets strip, gallery preview, WhatsApp CTA)
  2. `/about` — Club overview, Sabum Ihsan profile, short history of ITF Taekwon-Do (founded in 1966 by General Choi Hong Hi)
  3. `/training` — Patterns (*Tul*), Sparring (*Matsogi*), Power Breaking (*Kyokpa*), Special Technique (*Teukgi*), and Self-Defence (*Hosinsul*)
  4. `/belts-and-patterns` — Visual belt chart (`10th Gup` to `1st Gup`), Black Belt Dan grades (`1st–9th Dan`), and the 9 colour-belt patterns (`Chon-Ji`, `Dan-Gun`, `Do-San`, `Won-Hyo`, `Yul-Gok`, `Joong-Gun`, `Toi-Gye`, `Hwa-Rang`, `Choong-Moo`)
  5. `/tenets` — Courtesy, Integrity, Perseverance, Self-Control, and Indomitable Spirit
  6. `/schedule` — Weekly timetable by group, fees ("Contact us"), and grading checklist
  7. `/events` — Upcoming gradings/tournaments and filterable photo gallery with lightbox modal
  8. `/contact` — Trial booking form (opens WhatsApp with details pre-filled, zero database required), map placeholder, contact info, and FAQ accordion
- **Bilingual Toggle (`EN | BM`)**: English and Bahasa Malaysia across UI labels, syllabus content, FAQs, and WhatsApp booking templates.
- **Easy Content Editing**: All club info, schedule, events, gallery, curriculum, and FAQs live in `src/data/`.
- **SEO & Accessibility**: Per-page metadata, `sitemap.ts`, `robots.ts`, semantic HTML landmarks, keyboard navigation, and `prefers-reduced-motion` support.

## Editing Club Content

Update the TypeScript files inside `src/data/` before going live:

| File | What to edit |
| :--- | :--- |
| `src/data/club.ts` | Club name, full street address, WhatsApp number, email, social media links, `mapEmbedUrl`, `logoImageSrc`, `heroImageSrc`, `instructor.photoSrc`, and `siteUrl` |
| `src/data/schedule.ts` | Class timetable slots, age groups, fee summary, and grading checklist |
| `src/data/events.ts` | Upcoming gradings, tournaments, and seminars |
| `src/data/gallery.ts` | Gallery image paths, captions, categories, and alt text |
| `src/data/curriculum.ts` | Belts, patterns, Dan grades, training pillars, and tenets |
| `src/data/faq.ts` | Frequently asked questions |

Drop real logo and photo files into `public/images/` (see `public/images/README.txt`) and replace the `null` `imageSrc` values.

> **Before publishing live**: replace all `[PLACEHOLDER]` entries (full street address, email, social links, map URL, placeholder class slots, placeholder events, logo, and photos).

## Running Locally

Requires [Node.js LTS](https://nodejs.org/) (v20+).

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

To run checks and a production build:

```bash
npm run lint
npm run build
npm start
```

## Publishing Live

### Option A: Vercel (Recommended for Next.js)
1. Go to [vercel.com](https://vercel.com/) and sign in with GitHub.
2. Click **Add New → Project** and import `aiman07-dev/ansar-martial-arts`.
3. Keep the default Next.js build settings and click **Deploy**.
4. Update `siteUrl` in `src/data/club.ts` to your deployed URL.

### Option B: Netlify
1. Go to [netlify.com](https://netlify.com/) and connect your GitHub repository.
2. Netlify auto-detects Next.js (`npm run build`). Click **Deploy site**.

### Option C: GitHub Pages (Static Export)
Because this site has no server database, it can also run as a static export:
1. In `next.config.ts`, set `output: "export"` and `images: { unoptimized: true }` (plus `basePath: "/ansar-martial-arts"` if hosted on a subpath).
2. Add a GitHub Actions workflow to build `./out` and deploy it to GitHub Pages.
