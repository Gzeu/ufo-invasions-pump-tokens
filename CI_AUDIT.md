# CI audit — ufo-invasions-pump-tokens

Last detected failure: 🧪 Test Suite: npm cache is not found · ⛽ Gas Usage Report: npm cache is not found · 🧪 Test Suite: npm cache is not found

## Verification checklist
- `permissions: contents: read` in workflow
- `cache:` only when a lockfile is committed (npm / pnpm / yarn / pip / Cargo.lock)
- Build and test commands match the detected stack (TypeScript)
- No secrets in env; no dependency upgrade before CI is green

## Local reproduction
```
npm install
```
