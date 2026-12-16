# Yamin public website

The marketing site for Yamin, marketing intelligence that reads every channel, audit and creative in one place. Built by Lyxel & Flamingo.

It is a Next.js 16 App Router application with React 19, TypeScript, Tailwind CSS v4, PrimeReact v10, Redux Toolkit, and Jest.

For route ownership, folder conventions, metadata flow, and AI working notes, see [`docs/AI_CONTEXT.md`](docs/AI_CONTEXT.md).

**Live site:** <https://iamyamin.vercel.app/> (see [Deployment](#deployment))

## Routes

- `/`: the cinematic home page (content in `src/app/(public)/_lib/content.ts`)
- `/sitemap.html`: HTML list of public pages
- `/sitemap.xml`: XML sitemap for crawlers
- `/robots.txt`: blocks all crawlers until `SITE_INDEXABLE=true` (see `.env.example`)

About and Contact pages are removed for now. There is no contact or audit API yet: the audit form validates the address, then tells the visitor audits are not open, and sends nothing.

## Architecture

`src/app` holds route files, layouts, boundaries, styles, and page-specific `_components`, `_hooks`, `_lib`, and `_metadata` folders. Shared UI, layout pieces, store, utilities, hooks, and types live directly under `src`. The `(public)` route group owns the public shell without changing URLs. The root layout is the only document layout.

Server Components call data functions directly. PrimeReact is used through unstyled `App*` wrappers in `src/components/ui`, styled with Tailwind. Icons come from one sprite (`public/icons/sprite.svg`) via `<Icon />`. Favicons (`favicon.ico`, `icon.svg`, `apple-icon.png`) live in `src/app` and use the Yamin logo mark. Redux creates one store per provider instance through `makeStore`; the RTK Query base API is ready for future client interactions. There is no authentication or dark mode.

## Commands

```bash
npm install
npm run dev
npm run lint
npx tsc --noEmit
npm test
npm run test:coverage
npm run build
npm run format:check
```

Copy `.env.example` to `.env.local` if you want to customize public configuration. `NEXT_PUBLIC_SITE_NAME` is optional and validated by `src/lib/env.ts`. Set `SITE_URL` to the deployed website origin (for example, `https://www.your-domain.com`) before a production build. On Vercel it is optional: when unset, the project's production domain (`VERCEL_PROJECT_PRODUCTION_URL`, falling back to `VERCEL_URL`) is used. Set it once you attach a custom domain. Local development defaults to `http://localhost:3000`.

Use Node.js 22 LTS or 24 LTS for supported tooling engines.

## Deployment

| Item           | Value                                      |
| -------------- | ------------------------------------------ |
| Production URL | <https://iamyamin.vercel.app/>             |
| Hosting        | Vercel                                     |
| Repository     | `IamYaminAI/yamin-website` (branch `main`) |
| Build command  | `npm run build`                            |

There is no `vercel.json`; project settings and environment variables live in the Vercel dashboard.

### Production environment variables

| Variable                | Value                              | Notes                                                                |
| ----------------------- | ---------------------------------- | -------------------------------------------------------------------- |
| `SITE_URL`              | `https://iamyamin.vercel.app`      | Origin only, no path. Drives canonical, Open Graph and sitemap URLs. |
| `SITE_INDEXABLE`        | `false` until launch, `true` after | `robots.txt` blocks all crawlers unless this is `true`.              |
| `NEXT_PUBLIC_SITE_NAME` | `Yamin`                            | Optional.                                                            |

These values are baked in at build time, so redeploy after changing any of them or the domain.

### Release checklist

1. Run `npm run lint && npx tsc --noEmit && npm test && npm run build`. Outside Vercel, the build needs `SITE_URL` set.
2. Deploy to production on Vercel.
3. Open the live site, then check that `/sitemap.xml` and the home page's canonical tag use the production URL.
4. Check that `/robots.txt` matches the intended `SITE_INDEXABLE` setting.

When the domain changes, update `SITE_URL` in Vercel, redeploy, and update this section.

### Known issue (checked 16 December 2026)

The live build's canonical, Open Graph and sitemap URLs point to `https://yamin-orpin.vercel.app`, which returns 404. To fix it, set `SITE_URL` as above and redeploy. Remove this note once step 3 passes.
