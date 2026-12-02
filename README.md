# THINKSTILL Website

A responsive, static website for ThinkStill Technology. Built with HTML, CSS, vanilla JavaScript, and Vite.

## Run locally

1. Install [Node.js](https://nodejs.org/) (LTS).
2. Open this folder in a terminal.
3. Run `npm install`.
4. Run `npm run dev` and open the local URL shown in the terminal.

## Build

Run `npm run build`. Vite creates the production website in `dist/`.

## Deploy to Vercel

1. Upload this folder to a GitHub repository, or import the repository in Vercel.
2. In Vercel, choose **Add New → Project** and import the repository.
3. Vercel should detect Vite automatically. Confirm: Build Command `npm run build`; Output Directory `dist`.
4. Click **Deploy**. The included `vercel.json` also supplies these settings.

You can also deploy using the Vercel CLI after installing it: `npx vercel` (preview) or `npx vercel --prod` (production).

## Functional notes

- Navigation, technology filters, product detail dialogs, form validation, clipboard copy, and inquiry text download work in the browser.
- The inquiry form prepares a message locally; it does **not** send email or store submissions on a server. To receive inquiries automatically, connect a form service or provide a destination email and configure a backend/form endpoint.
