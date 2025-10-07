## Quick orientation

This is a small Java console project containing two grid-based games: Sliding Puzzle and Dots & Boxes.
Files of interest: `GameHub.java` (launcher), `GridGame.java` (framework), `GameController.java` (game loop),
`SlidingPuzzleGame.java`, `DotsAndBoxesGame.java`, `Grid.java`, `Player.java`, and the IO abstractions
`InputService.java` / `OutputService.java` + their console implementations.

## Big-picture architecture (what to know)
- GridGame (abstract base): central framework for all grid-based games. Subclasses implement game-specific
  lifecycle hooks: `setSize()`, `initializeGame()`, `displayGrid()`, `processUserInput()`, `makeMove()`,
  `checkWinCondition()`, `displayWinMessage()`.
- GameController: orchestrates the interactive loop for any `GridGame`. Agents should modify game behavior
  by changing GridGame subclasses or GameController only when aware of the loop semantics (replay, quit handling).
- Input/Output are abstracted by `InputService`/`OutputService`. Default implementations are
  `ConsoleInputService` and `ConsoleOutputService` — inject test doubles by using constructors that accept
  these interfaces (e.g., `new SlidingPuzzleGame(InputService, OutputService)`).

## Important conventions & patterns (project-specific)
- "quit" is the canonical exit token: implemented via `GridGame.isQuitCommand(String)` and `requestExit()`.
  Do not change the keyword without updating all call sites.
- Grid indexing is 0-based (row, col). Most user-facing prompts also expose 0-based coordinates for edges
  (Dots & Boxes). Examples:
  - Dots & Boxes: even/even => DOT, even/odd => H_EDGE, odd/even => V_EDGE, odd/odd => BOX (see `DotsAndBoxesGame.initializeGame()`).
  - Sliding Puzzle: tiles are numbered 1..N with a shared empty piece (value 0) in `SlidingPuzzlePiece`.
- Scores and player state are stored in `Player.topScores` as Map<Integer, Map<String,Integer>> where the inner
  key is a grid key produced by `toGridKey(rows,cols)` (format `"{rows}x{cols}"`).
- Adding difficulty levels: call `addDifficultyLevel(int, String)` from a `GridGame` subclass (used in constructors).

## Typical edit targets and examples (concrete)
- Add a new difficulty label for Sliding Puzzle: edit `SlidingPuzzleGame()` constructor and add `addDifficultyLevel(7, "Ultra");`.
- Change how edges render in Dots & Boxes: edit `DotsAndBoxesPiece.getDisplayToken()` or `maybeColorToken()` in `DotsAndBoxesGame`.
- Create unit-testable runs: instantiate game with test IO implementations and call `startGame()`; tests should inject deterministic
  `InputService` that returns pre-sequenced lines.

## How to build/run (Windows PowerShell)
From the project folder (where the .java files live):

```powershell
# compile all sources
javac -d out -encoding UTF-8 *.java

# run the game hub (menu that launches both games)
java -cp out GameHub

# run a specific game directly
java -cp out SlidingPuzzle
java -cp out DotsAndBoxes   # DotsAndBoxes main enables colored edges by default
```

Notes: keep your working directory at the source root. If filenames or packages change, update the classpath and package names accordingly.

## Debugging and common runtime behaviors
- Entry points: `GameHub.main`, `SlidingPuzzle.main`, `DotsAndBoxes.main`.
- `GameController` drives the flow: it calls `setSize()`, `initializeGame()`, `displayGrid()`, then loops on `processUserInput()` until
  `checkWinCondition()` or `requestExit()` is set.
- To instrument or add telemetry, prefer extending `GridGame` to expose hooks or wrap `InputService`/`OutputService` rather than editing
  `GameController` unless your change affects the global loop semantics.

## What to avoid / compatibility notes
- Do not break `InputService`/`OutputService` signatures; they are used across many classes.
- Preserve the `toGridKey(rows,cols)` format when reading or writing player scores so `Player` lookups continue to work.
- Many classes rely on side-effectful `GameGrid` resizing (`Grid.resize`) and `Tile` occupant timestamps; preserve semantics when refactoring.

## Helpful searches for agents
- Find the main loop: search for `GameController.java` and usages of `startGame()`.
- Find quit handling: search `isQuitCommand(` and `requestExit()`.
- Find grid patterns: search `DotsAndBoxesGame.initializeGame()` and `SlidingPuzzleGame.initializeGame()`.

If any of the assumptions above are incorrect or you'd like more detail (examples, common change PRs, or unit test scaffolds), tell me which area to expand.
