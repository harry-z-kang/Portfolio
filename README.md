# Harry Kang's portfolio

The `main` branch uses Next.js Pages Router and React. Portfolio data lives in
`activities.ts`, `projects.ts`, and `lyrics.ts`; pages are generated at build time.
The existing `/api/*` endpoints expose those same data modules.

Use Node.js 24, then run:

```sh
npm ci
npm run dev
npm run lint
npm run typecheck
npm run build
npm start
```

`typecheck` runs native TypeScript 7 through the `typescript-native` npm alias.
The `typescript` alias supplies Microsoft's TypeScript 6 compatibility API for
ESLint and Next.js tooling. The build runs the TypeScript 7 check before Next.js.
This follows Microsoft's recommended side-by-side setup:
https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/#running-side-by-side-with-typescript-6.0

The compiler alias is separate from `typescript-eslint`'s optional
`@typescript/native` peer, which expects an experimental compiler API.

When updating dependencies with `npm-check-updates`, use `--peer` so framework
requirements are respected. For example, Next.js 16.5.2 requires Sass 1.x, so
Sass 2.x must wait until Next.js supports it. The `upkgs` helper uses this option.

ESLint stays on 9.x to match the lint plugins bundled with Next.js. `upkgs`
excludes ESLint from automatic major upgrades; `npm update` still installs
available updates within the declared 9.x range. Peer dependency checks remain
enabled for installation and updates.

Next.js uses its default Turbopack bundler for development and production builds.
The `yew` branch contains the Rust/WebAssembly version and its Trunk/Vercel setup.
