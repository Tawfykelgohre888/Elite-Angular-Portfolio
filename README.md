# Elite Angular Portfolio

A single page developer portfolio built with Angular 21 and Tailwind CSS 4. Everything is on one page: hero, about, skills, experience, projects and contact, with a sticky nav that highlights the section in view.

## What is in it

- Hero section with an animated intro
- About, skills, experience, projects and contact sections
- Scroll spy: the nav highlights the section currently on screen
- A `reveal-on-scroll` directive that animates sections into view
- Cursor glow effect that follows the pointer
- Project cards with tags and links
- Contact form with validation and a submitting state

## How the data works

`PortfolioService` holds the profile, skills, experience and projects as signals, so the sections read from one place and re-render when the data changes. There is no backend: `mockApiInterceptor` answers the contact form `POST /api/mock/contact` with a delayed fake response, which keeps the site self contained while still going through the same `HttpClient` path a real endpoint would use.

## Stack

- Angular 21, standalone components
- Signals for state, no NgRx
- Tailwind CSS 4 through PostCSS
- Functional HTTP interceptor for the mocked contact endpoint
- Deployed on Vercel

## Run locally

```bash
npm install
npm run dev
```

Then open `http://localhost:4200`.

## Build

```bash
npm run build
```

## Live site

https://elite-angular-portfolio.vercel.app
