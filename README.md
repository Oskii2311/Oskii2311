### Hi, I'm Oskar

Frontend developer working mostly with **React, Next.js and TypeScript**.

I like digging into framework-level bugs. When something breaks in Next.js or Apollo Client, I isolate it into a minimal reproduction and report it upstream.

#### Bug reports with minimal reproductions

| Project | Issue | Reproduction |
| --- | --- | --- |
| Next.js | [Infinite prefetch loop when a `<Link>` href matches a `redirects()` source](https://github.com/vercel/next.js/issues/97329) — fixed | [prefetch-loop](https://github.com/Oskii2311/prefetch-loop) |
| Next.js | [`GoogleTagManager`: `dataLayer` prop is pushed after the `gtm.js` event](https://github.com/vercel/next.js/issues/101955) | [next-gtm-datalayer-order](https://github.com/Oskii2311/next-gtm-datalayer-order) |
| Apollo Client for Next.js | [`PreloadQuery`-transported boundary re-suspends during hydration recovery despite fully cached data](https://github.com/apollographql/apollo-client-integrations/issues/568) | [apollo-suspense-hydration-repro](https://github.com/Oskii2311/apollo-suspense-hydration-repro) |
| React Doctor | [React Compiler not detected when `withSentryConfig` is imported from `@sentry/nextjs/config`](https://github.com/millionco/react-doctor/issues/2872) | — |

#### Stack

React · Next.js (App Router) · TypeScript · GraphQL / Apollo Client · styled-components · Jest · Playwright

Most of my day-to-day work lives in private repositories.
