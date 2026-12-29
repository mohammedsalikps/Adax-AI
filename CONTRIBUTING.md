# Contributing

Thanks for taking a look. This is a small frontend demonstration maintained by one person, so
the process is deliberately light.

## Setup

Requires Node.js 20.19 or newer (the checks below were run on Node.js 22) and npm.

```bash
npm ci
npm run dev
```

There is no backend and no environment configuration: all data is mock data held in the
browser's `localStorage`.

## Checks before a pull request

```bash
npm run lint     # oxlint
npm run build    # tsc -b + vite build
```

CI runs the same two commands on every push to `master` and on pull requests. Please also:

- keep screens away from storage: everything goes through `mockDb` in `src/mock/db.ts`;
- keep the safety labels (the demonstration notices, "Doctor-entered", "Not mentioned in
  transcript") intact, and never make the draft extractor diagnose or suggest treatment;
- use only fictional data, never real patient information;
- never commit keystores, `android/keystore.properties` or `.env` files (all git-ignored).

If you change the web app and use the Android shell, rebuild and run `npx cap sync android`
as described in the README. Android builds are not part of CI.

## AI-assisted development

Parts of this project are developed with Claude Code. AI-assisted commits carry a
`Co-Authored-By: Claude` trailer, and all changes are reviewed by the maintainer before they
are merged. If you use an AI assistant for a contribution, say so in the pull request and make
sure you have read, run and understood the change yourself.
