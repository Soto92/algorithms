# Tests

Jest test suites for the source tree. The configuration lives in the repository root:

- `jest.config.js` uses the `ts-jest` preset.
- Tests match `**/__tests__/**/*.test.ts`.
- `npm test` is currently a placeholder; run Jest directly with `npx jest`.

## Layout

| Folder | Covers |
| --- | --- |
| [`2025/`](2025/README.md) | Solutions from `src/2025`. |
| `2025/DungeonGameAlg/` | The Dungeon Game implementations. |

## Writing a test

Tests import the implementation directly and use TypeScript:

```ts
import { calculateMinimumHP } from "../../../2025/DungeonGameAlg/DFS";

describe("calculateMinimumHP", () => {
  it("returns 7 for the classic dungeon", () => {
    expect(
      calculateMinimumHP([[-2, -3, 3], [-5, -10, 1], [10, 30, -5]])
    ).toBe(7);
  });
});
```

## Commands

```bash
npx jest                 # run all tests
npx jest --watch         # watch mode
npx jest DFS             # run files/describes matching "DFS"
npx jest --coverage      # coverage report
```

## Concepts

- **Unit test**: exercises one function or class in isolation.
- **Arrange–Act–Assert**: set up input, call the code, check the result.
- **Edge cases**: empty input, single element, all-negative values, duplicates, and the maximum constraints are usually where bugs hide.
- **Regression test**: add a test for every bug you fix so it cannot silently return.
