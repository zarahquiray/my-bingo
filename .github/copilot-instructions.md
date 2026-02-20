# Copilot Instructions for Soc Ops

## Development Checklist (Run Before Committing)
- [ ] `npm run lint` - ESLint validation passes
- [ ] `npm run build` - TypeScript compilation succeeds
- [ ] `npm run test` - All Vitest tests pass

## Project Overview
React social Bingo game (TypeScript, Vite, Tailwind v4). Users mark squares matching prompts to get 5-in-a-row. Auto-deploys to GitHub Pages.

## Architecture
- **State**: `useBingoGame` hook with versioned localStorage (`STORAGE_VERSION`)
- **Logic**: Pure functions in [bingoLogic.ts](src/utils/bingoLogic.ts) - `generateBoard()`, `toggleSquare()`, `checkBingo()`
- **Flow**: `App.tsx` → `useBingoGame` → `GameScreen`/`StartScreen` → `BingoBoard` → `BingoSquare`

## Critical Patterns
- **Async State Updates**: Use `queueMicrotask()` to avoid race conditions ([useBingoGame.ts#L178-L182](src/hooks/useBingoGame.ts#L178-L182))
- **SSR Guards**: Check `typeof window !== 'undefined'` for all localStorage ops
- **Immutability**: Game logic returns new arrays, never mutates
- **Center Free Space**: Always at index 12 in 5×5 grid (25 squares total)

## Development

### Commands
```bash
npm run dev      # Vite dev server (port 5173)
npm run build    # TypeScript + production build
npm run test     # Run Vitest once
npm run lint     # ESLint check
```

### Testing
- Vitest + jsdom + Testing Library ([setup.ts](src/test/setup.ts))
- Test pure logic in [bingoLogic.test.ts](src/utils/bingoLogic.test.ts)

### Tailwind CSS v4
- Config via `@theme` in [index.css](src/index.css) - no config file
- Custom tokens: `bg-accent`, `text-marked-border`
- Use native opacity: `bg-black/50`
- Follow [frontend-design.instructions.md](.github/instructions/frontend-design.instructions.md)

## Key Conventions
- **Types**: Centralized in [types/index.ts](src/types/index.ts) - use `type` for aliases, `interface` for objects
- **Questions**: Edit [questions.ts](src/data/questions.ts) - needs 24+ entries
- **ESLint**: Flat config ([eslint.config.js](eslint.config.js)) with React Hooks enforcement
- **Deployment**: GitHub Pages, auto base path from `VITE_REPO_NAME` ([vite.config.ts#L7](vite.config.ts#L7))

## AI Agents
- Design: `.github/instructions/frontend-design.instructions.md` + `.github/instructions/tailwind-4.instructions.md`
- TDD: `tdd-red`, `tdd-green`, `tdd-refactor` agents
- Review: `UI Review` agent

## Adding Features
1. Logic → [bingoLogic.ts](src/utils/bingoLogic.ts) + tests
2. Types → [types/index.ts](src/types/index.ts)
3. State → `useBingoGame` hook
4. UI → Update components
