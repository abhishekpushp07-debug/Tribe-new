# Rules for every coding agent in this repo

Owner: Abhishek. Added 8 Dec 2026.
Claude Code reads this file by itself when the repo has no `CLAUDE.md`. When there is one, it imports this file with `@AGENTS.md`.

## The owner's words (verbatim)

> simplicity first: minimum code, any overengineering shows at a glance
>
> question every single big picture abstraction, and ruthlessly cut the number of branches and LOC by 2-4x. have extreme simplicity, strictly typed code, discriminated unions, and look up ai linting rules

## How to follow them

1. **Every abstraction earns its place.** An interface, base class, layer, wrapper, factory or config option needs two real users today or a written reason. Otherwise, inline it.
2. **Simplify pass.** Once the tests pass, cut branches and lines, aiming for 2 to 4 times fewer. Report the line count and complexity before and after.
3. **Simplicity never removes protection.** Tests, security, money and data-safety checks, and accessibility stay.
4. **Strict types.**
   - TypeScript: turn on `strict`, `noUncheckedIndexedAccess` and `exactOptionalPropertyTypes`. No `any`, no `as` cast except `as const`, and no non-null `!`.
   - Python: type hints everywhere, checked by pyright or mypy in strict mode.
   - Kotlin: warnings are errors, and no `!!`.
5. **Discriminated unions for every state with variants**, such as loading, empty, error and ready, or payment and upload states.
   - Match every case, with no catch-all:
     - TypeScript: a `switch` on a literal `kind` field;
     - Python: `Literal` tags with a Pydantic discriminator, and `match` ending in `assert_never`;
     - Kotlin: a `sealed interface` with a `when` that has no `else`.
   - Never use flags that can contradict each other, such as `isLoading` together with `error`.
6. **Lint is the law.** Lint runs at pre-commit and in CI, and a lint failure blocks the merge.
   - TypeScript: typescript-eslint `strict-type-checked` and `switch-exhaustiveness-check`, ESLint `complexity` and `max-depth`, and knip for unused code.
   - Python: ruff, plus pyright or mypy in strict mode.
   - Kotlin: detekt with the complexity rules on, and ktlint.
   - Everywhere:
     - no `as unknown as`;
     - no default exports, except where the framework requires one (for example, Next.js `page.tsx`);
     - no cyclic imports, no `eval`, and no secrets in code.
   - Disabling a rule needs a one-line reason next to it.

## Skills

Claude Code loads the skills in `.claude/skills/` automatically. Other agents (Codex, Cursor, Emergent) should open `.claude/skills/<name>/SKILL.md` and follow it when the task fits.

**lean-context** is always on, to keep token use low:
- Search first, and read only the lines you need. Never read the same file twice.
- Do bulk work in code, and print only counts and the first few rows.
- Cap command output (`| head -c 3000`).
