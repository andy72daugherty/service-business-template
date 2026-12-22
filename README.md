# Local Service Business Landing Page Template

A lightweight, single-file HTML/CSS/JavaScript landing page template designed for local service businesses and trades (HVAC, plumbing, welding, electrical, landscaping, etc.). 

Built to convert local traffic into phone calls and quote requests with zero frameworks, build steps, or external dependencies.

## Key Features

* **Config-Driven Setup:** Update business details, phone numbers, services, reviews, service areas, and brand accent colors in one `SITE_CONFIG` JavaScript object without digging through HTML.
* **Built-In Local SEO:** Dynamically populates page `<title>`, meta descriptions, and [Schema.org](https://schema.org) `LocalBusiness` JSON-LD structured data on load [0.1.2].
* **Conversion-Focused Layout:** Includes sticky click-to-call navigation, trust highlights, service cards, customer testimonials, service area pills, and a free estimate request form.
* **Resilient Photo Gallery:** Displays recent project photos and automatically hides missing image cards or collapses the entire section if no photos are provided.
* **Responsive & Fast:** Mobile-first CSS Grid layout with zero external libraries or fonts to slow down load times.

## Quick Start

1. Clone or download this repository.
2. Open `index.html` and locate the `SITE_CONFIG` object inside the `<script>` tag.
3. Replace the placeholder values (business name, city/state, phone number, services, reviews, and hex colors).
4. Add your project images (e.g., `job1.jpg`, `job2.jpg`, `job3.jpg`) to the root folder, or clear the `photos` array to hide the gallery.
5. Open `index.html` in any browser to preview, or deploy directly to GitHub Pages, Vercel, or Netlify.

## Connecting the Quote Form

By default, the estimate form runs in demo mode and displays a confirmation message on submit. To receive real leads in production, connect the `<form id="lead-form">` to a form backend such as Formspree, Web3Forms, or Netlify Forms.

## Live Demo
Visit https://service-business-template-lac.vercel.app/ to view a live demo of the template.
