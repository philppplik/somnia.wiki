# Frameworks

## Source editing versus framework integration

The Code Studio accepts text/code files, including HTML, CSS, JS, JSX, TS and TSX in its source registry. Opening one of these files is not proof that Somnia compiles it, runs a dev server, renders its framework components or supports server-side rendering.

The released 12.2 alpha live view supports project-relative resources and relative ES module chains for web pages. It does not establish an integrated package-manager/dev-server workflow. ES module cycles remain unsupported in the checked alpha.

## New integrations

**In development, not a released-use claim:** integrated Next.js, Astro, Nuxt and SvelteKit workflows. No compatibility matrix or automatic package installation is promised here. Use your project's own supported CLI/toolchain until a Somnia release documents the integration and limits.

Tailwind and Bootstrap files can be edited as project source, but this wiki does not claim a dedicated framework compiler or full visual component support. Somnia's own use of React, Tailwind and UI primitives to build its interface is unrelated to support for a user's framework project.

## Components

Somnia's Components panel stores reusable HTML blocks and variants. The documented library is per app profile, not automatically a framework package or a project-synced dependency. Replacing a component variant can replace structure; inspect the result and use Undo if needed.

Component thumbnails run in a restricted preview. The older component-browser guide notes that external/linked styles can be absent, so an unstyled thumbnail is not proof that the project's live page is broken.

Sources: [Code studio registry](https://github.com/philppplik/somnia/blob/main/phase1/src/lib/studios/code.ts), [component system](https://github.com/philppplik/somnia/blob/main/docs/features/component-system.md), [component browser](https://github.com/philppplik/somnia/blob/main/docs/features/component-browser.md), [alpha.5 release](https://github.com/philppplik/somnia/releases/tag/v12.2.0-alpha.5).