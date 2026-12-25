# CCLAW · Law firm website prototype

[View the prototype](https://cclaw-nu.vercel.app) · [Page layouts](app) · [Content configuration](lib/placeholders.ts) · [Client handoff](CLIENT_HANDOFF.md)

A Next.js and TypeScript prototype for a law practice. Visitors can explore practice areas, read an attorney profile and try an enquiry form. The site uses Tailwind CSS and Lucide icons.

**Prototype only.** The form validates input locally and displays a simulated confirmation. It does not send an enquiry. Use fictional examples and keep confidential information out of the form.

## Design and implementation

| Area | What to review |
| --- | --- |
| [Home page](app/page.tsx) | Reusable sections lead from the firm's introduction to services and contact. |
| [Navigation](components/layout/Navigation.tsx) | Compare the desktop links with the mobile menu and its keyboard behaviour. |
| [Enquiry form](components/sections/ContactSection.tsx) | Try an empty submission, correct a field and inspect the confirmation state. |
| [About](app/about/page.tsx) and [practice areas](app/practice-areas/page.tsx) | Both pages compose shared components with content from the central configuration. |

## Development

```sh
npm install
npm run dev
```

Open [localhost:3000](http://localhost:3000). Run `npm run build` to check the production build and `npm start` to serve it.

## Before launch

Confirm the firm's branding, attorney credentials, practice descriptions, imagery, office details and consultation policies. The map is a placeholder. Connect an approved intake service and review privacy requirements before accepting real enquiries. The [handoff notes](CLIENT_HANDOFF.md) cover the remaining client review.
