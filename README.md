# Glorious Gameplan Website

The live landing page for **[Glorious Gameplan LLC](https://gloriousgameplan.com)**, my digital education brand for high-achieving first-generation college students.

**Live site:** [gloriousgameplan.com](https://gloriousgameplan.com)

## What it does

- Introduces the brand and its manifesto
- Lays out the three-step product ladder (The Genesis Audit, the Genesis Course and Dashboard, and the Career Combo) with pricing
- Captures waitlist signups with an interest picker (one product, the full launch, or both)

20+ people have used the products so far.

## How it's built

One self-contained `index.html`, with no framework and no build step.

- **HTML, CSS and vanilla JavaScript**, with custom properties for the brand palette (ink, bone, oxblood and gold) and Google Fonts (Fraunces, Inter Tight and JetBrains Mono)
- **Waitlist form on Netlify Forms**, with a honeypot field to block bots. JavaScript submits it in the background, so the visitor never leaves the page, and it shows a success or retry message. The form still works without JavaScript.
- **Product links prefill the form:** clicking "Get notified" on a product selects the matching interest in the waitlist
- **Self-sizing wordmark:** a small script measures the "Glorious" text and scales "GAMEPLAN" and the tagline to match its width, so the logo holds its proportions at any screen size
- **Responsive layout** with breakpoints at 980px and 640px, plus CSS-only animations (staggered hero entrance and a scrolling marquee)

I designed the brand and wrote the copy, and built the page using Claude as my AI coding partner.

## Run it locally

Open `index.html` in a browser. The waitlist form only submits when the page is deployed on Netlify.
