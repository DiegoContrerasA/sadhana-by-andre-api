# Sadhana by Andre — API

API de Sadhana by Andre (NestJS 12, TypeScript, ESM).

## Comandos

```bash
npm install            # instala dependencias y los hooks de husky
npm run start:dev      # servidor de desarrollo en http://localhost:3000
npm run build          # compila a dist/
npm run biome:check    # formato, imports y lint (Biome, con --write)
npm run typecheck      # tsc --noEmit
npm run test:run       # pruebas unitarias (Vitest)
npm test               # pruebas unitarias en modo watch
npm run test:e2e       # pruebas end-to-end
```

## Commits

Husky corre en cada commit:

- **pre-commit**: Biome sobre los archivos del commit, typecheck, pruebas unitarias y e2e.
- **commit-msg**: commitlint valida el formato `<type>(<scope opcional>): <subject>`.
