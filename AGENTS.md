# Agent instructions

n8n-nodes-noderings is an n8n community node package for the NodeRings API (a regular
node and a trigger node), built and linted with `@n8n/node-cli`.

## Commands

Use Node.js 24 and run `npm ci` once.

| Task | Command |
| --- | --- |
| Full check (Prettier check, lint, build, unit tests; what CI runs) | `npm run check` |
| Lint only (warnings and unused disable comments fail) | `npm run lint` |
| Lint one file | `npx eslint --max-warnings 0 nodes/NodeRings/shared/utils.ts` |
| Auto-fix lint, format | `npm run lint:fix`, `npm run format` |
| Unit tests (they load `dist/`, so build first) | `npm run build && npm test` |
| Enable the pre-push hook | `npm run hooks` |

Run `npm run check` before you finish; it must pass. It writes only `dist/`.

## Constraints

- `eslint.config.mjs` must stay exactly the `@n8n/node-cli` default: the package is in
  n8n strict mode (`"n8n": { "strict": true }`) and `n8n-node lint` fails if it changes.
- No runtime `dependencies` in `package.json`; n8n does not verify packages that have any.
- Nothing is generated or copied in from elsewhere. `dist/` is build output.
- Prettier formats code and JSON; Markdown and `.github/` are excluded (`.prettierignore`).

## Rules

- Never silence a check (nolint, eslint-disable, noqa, type: ignore, `as any`,
  rubocop:disable) to get green. Fix the cause. A suppression needs the specific rule
  name and a reason, for example
  `// eslint-disable-next-line n8n-nodes-base/node-param-default-missing -- set by n8n`.
- Do not loosen `tsconfig.json` (`strict`, `noUncheckedIndexedAccess`).
- Follow `CONTRIBUTING.md` and n8n's UX guidelines for names, descriptions and errors.
