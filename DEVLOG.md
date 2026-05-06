# DEVLOG — PA3: Maze Escape Using DFS

---

## Entry 1 — Reading the Starter Code and Understanding the Structure

**Issue:** Before writing any DFS, I needed to understand all the provided pieces and how they fit together.

**Observations:**
- `generateMaze()` fills the grid with 0s (open) and 1s (walls) using a 70/30 split.
- `chooseBoundaryCell()` loops until it finds an open cell on one of the four edges.
- `printPath()` walks backward from `exitcell` using `parent_r` and `parent_c` until it reaches the entrance — this means I *must* fill those arrays correctly or the path reconstruction will be wrong.
- The `dr[]` and `dc[]` arrays are global and represent up, right, down, left in that order.

**Attempts Made:**
- Traced through `printPath()` manually with a 3×3 example to understand the backward walk.
- Drew a small grid and labeled which cell would be `parent_r[r][c]` for each step.

**Resolution:**
- Clear understanding established. The DFS function signature from the README is:
  `bool dfs(int r, int c, const vector<vector<int>>& maze, vector<vector<bool>>& visited, vector<vector<int>>& parent_r, vector<vector<int>>& parent_c, int exit_r, int exit_c)`

---

## Entry 2 — Writing the DFS Skeleton and Base Case

**Issue:** Where should the base case go — before or after marking visited?

**Observations:**
- If I mark visited before checking the base case, the exit cell gets marked visited. That's fine since we return immediately anyway.
- But placing the base case *first* (before marking visited) is cleaner and avoids any edge case where entrance == exit.

**Attempts Made:**
- Tried base case after `visited[r][c] = true` — worked fine on most tests.
- Moved base case to the very top — cleaner and still correct.

**Resolution:**
- Final order: check base case → mark visited → explore neighbors.

---

## Entry 3 — Segfault on First Run

**Issue:** Program crashed immediately on a 5×5 maze.

**Error Message:**
```
Segmentation fault (core dumped)
```

**Symptoms:**
- DFS was moving up from row 0, computing `nr = -1`, then accessing `maze[-1][c]`.

**Attempts Made:**
- Added a bounds check as the first thing inside the neighbor loop:
  `if (nr < 0 || nr >= N || nc < 0 || nc >= M) continue;`
- Tested again — no crash.

**Resolution:**
- Bounds check must come before *any* access to `maze[nr][nc]` or `visited[nr][nc]`. Order of checks matters.

---

## Entry 4 — Infinite Recursion / Stack Overflow

**Issue:** Program hung and eventually crashed on open mazes.

**Error Message:**
```
Segmentation fault (stack overflow)
```

**Symptoms:**
- DFS was bouncing between two adjacent open cells forever.

**Attempts Made:**
- Realized I had the visited check in the code but wasn't actually setting `visited[r][c] = true` before exploring neighbors.
- Added `visited[r][c] = true;` right after the base case check.
- Also confirmed `if (visited[nr][nc]) continue;` was in the neighbor loop.

**Resolution:**
- Both pieces are required: mark current cell visited, AND skip already-visited neighbors. Missing either one causes infinite loops.

---

## Entry 5 — Path Printed Wrong Coordinates

**Issue:** `printPath()` printed `(−1, −1)` in the middle of the path output.

**Symptoms:**
- The path would start correctly then suddenly jump to `(-1, -1)` and loop.

**Attempts Made:**
- Checked where `parent_r` and `parent_c` are initialized — they start as `-1` everywhere.
- Realized I was setting the parent *after* the recursive call, meaning cells along dead-end branches were getting wrong parents overwritten.
- Moved the parent assignment to *before* `dfs(nr, nc, ...)` is called.

**Resolution:**
- Correct order inside the neighbor loop:
  1. `parent_r[nr][nc] = r;`
  2. `parent_c[nr][nc] = c;`
  3. `if (dfs(nr, nc, ...)) return true;`
- Path now prints correctly end-to-end.

---

## Entry 6 — Testing No-Path Cases and Final Verification

**Issue:** Needed to confirm the "No path exists." branch works and doesn't crash.

**Symptoms:**
- Early versions would sometimes segfault instead of printing the no-path message when the entrance was near a wall cluster.

**Attempts Made:**
- Constructed a manual 3×3 maze where S is surrounded by walls and ran DFS on it.
- Confirmed DFS returns `false` and `main()` prints `\nNo path exists.\n` cleanly.
- Also tested a 10×10 maze to check performance — no issues.
- Ran several 5×5 mazes back to back; both path-found and no-path cases printed correctly.

**Resolution:**
- All cases verified. Compiled with:
  `g++ -std=c++17 main.cpp -o maze`
  No warnings. Output matches the expected format from the Output Guide exactly.
