# MWITONGO E&E Co. Ltd

Company website for the consultancy, business services and digital transformation work presented by MWITONGO E&E. The bilingual landing page contains service information, a gallery, a downloadable company profile and contact options.

## Run locally

Use Node.js 22 LTS and npm.

```sh
npm ci
npm run dev
```

Open the Vite URL printed in the terminal. Review the English and Kiswahili content, navigation and gallery before wiring submissions to a real service.

## Edit and configure

- `index.html` contains the main landing content, metadata, bilingual copy and configuration hooks.
- `public/landing.css` and `public/landing.js` hold the standalone landing styling and interactions; `public/` also contains the gallery, company profile, logos and web manifest.
- For forms, use an approved development Formspree endpoint in the `formspree-endpoint` meta setting in `index.html`. Keep credentials in the host's secret settings; do not add them to the repository.
- Replace placeholder origin values in `public/sitemap.xml` and any site metadata before release. Confirm the publicly listed company details.

## Verify and publish

Run `npm run typecheck`, `npm run lint`, and `npm run build`; use `npm run preview` for a local production check. Netlify publishes `dist/` according to `netlify.toml`. The checked-in WebP build and optional Netlify deployment workflows run on `main`; running the production deployment requires the repository's authorized Netlify configuration.
