# Hightower Web Studio

Astro and Tailwind CSS starter site for `hightowerwebstudio.com`, currently focused on a single-page website estimate form for small business clients.

## Setup

Install dependencies:

```bash
npm install
```

This project uses Tailwind CSS through the `@tailwindcss/vite` plugin. Most styling lives directly in Astro markup as utility classes; `src/styles/global.css` only imports Tailwind.

Run the local dev server:

```bash
npm run dev
```

Build the static site:

```bash
npm run build
```

## Formspree

The form currently uses a placeholder endpoint:

```html
https://formspree.io/f/YOUR_FORM_ID
```

Replace that value in `src/pages/index.astro` with your real Formspree form endpoint before publishing.

The estimator writes these hidden fields into the form submission:

- `estimated_hours`
- `estimated_price`
- `selected_features`

Logo uploads are included with `enctype="multipart/form-data"`, but file upload support depends on your Formspree plan.
