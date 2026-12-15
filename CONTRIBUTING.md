# Contributing

## Setup
```bash
cp .env.example .env.local
cp backend/.env.example backend/.env
npm install
cd backend && npm install && npx prisma generate && npx prisma migrate dev
```
Run the API with `cd backend && npm run start:dev` and the web app with `npm run dev`.

## Workflow
1. Branch from `main` using `feat/<topic>`, `fix/<topic>`, `chore/<topic>`, `docs/<topic>` or `ci/<topic>`.
2. Keep commits small and use [Conventional Commits](https://www.conventionalcommits.org/)
   (`feat:`, `fix:`, `docs:`, `test:`, `chore:`, `ci:`).
3. Run the checks before pushing:
   ```bash
   npm run lint && npm run test:frontend
   cd backend && npm test -- --runInBand && npm run build
   ```
4. Open a pull request using the template. CI (frontend and backend jobs) must pass before merging.

## Tests
- Backend unit tests are `*.spec.ts` files next to the code, run with Jest.
- Frontend smoke tests live in `tests/`.
- Add or update a test for every bug fix and new endpoint.

## Security
Never commit `.env*` files, credentials or database dumps. Report vulnerabilities privately rather than in a public issue.
