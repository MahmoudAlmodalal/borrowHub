# BorrowHub

An Arabic RTL Next.js prototype for university lab equipment lending. It demonstrates student requests, supervisor review, counter pickup and return, and inventory monitoring with sample records.

## Start

```sh
npm ci
npm run dev
```

Open the local URL printed by Next.js. Use the student catalog to explore available devices, then use the demo roles to review the workflow. These screens are for evaluation only: do not use real student data or rely on the demo to reserve equipment. Role switching is not production authentication.

```sh
npm run typecheck
npm run build
npm start
```

The development server starts without a build. The production preview requires `npm run build` first.
