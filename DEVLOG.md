# DEVLOG — PA3: Maze Escape Using DFS

---

## Entry 1 — Getting Started, Reading Through Everything

So I forked the repo and opened the starter code. Honestly at first I was a little confused about what I even needed to do. I read through all the provided functions and tried to figure out what was already done vs what I had to write.

The main thing I noticed is that `printPath()` walks *backward* from the exit to the entrance using `parent_r` and `parent_c`. So if I don't fill those arrays right in my DFS, the path is going to be completely wrong or crash. That felt like the trickiest part.

I drew a small 3x3 grid on paper and traced through what `parent_r[r][c]` would store at each step. That actually helped a lot before writing any code.

---

## Entry 2 — Writing the First Version of DFS

Started writing `dfs()`. I used the function signature from the README. First thing I did was handle the base case — if we're already at the exit, return true. Seemed obvious but I wanted to make sure I had that locked in before anything else.

Then I added the loop over the 4 directions using `dr[]` and `dc[]` like the instructions said. At this point I hadn't added any checks yet, just the basic structure. Compiled fine but immediately crashed when I ran it.

---

## Entry 3 — Segfault, Bounds Check

Got a segfault on the first real run. I kind of expected something would go wrong.

After thinking about it I realized DFS was trying to go up from row 0, so `nr` became `-1` and then it tried to access `maze[-1][c]` which obviously doesn't exist.

Fixed it by adding a bounds check at the top of the neighbor loop:
```
if (nr < 0 || nr >= N || nc < 0 || nc >= M) continue;
```

Ran it again — no more segfault. Small win.

---

## Entry 4 — Program Just Froze, No Output

This one was annoying. The program would just hang forever and never print anything. Had to force quit it.

I stared at the code for a while before realizing I never actually marked cells as visited. So DFS would go right, then the next call would go left back to where it started, then right again, forever.

Added `visited[r][c] = true;` at the start of the function and `if (visited[nr][nc]) continue;` in the neighbor loop. That fixed the infinite loop immediately. Should have caught that earlier honestly.

---

## Entry 5 — Path Was Printing Garbage

Okay so DFS was finding the exit but `printPath()` was printing `-1, -1` coordinates in the middle of the path. Clearly something wrong with how I was setting the parent arrays.

I looked at `printPath()` again and realized it depends entirely on `parent_r` and `parent_c` being set correctly for every cell along the path. I had the assignment in the wrong place — I was setting the parent *after* the recursive call returned, which was too late.

Moved it to *before* calling `dfs(nr, nc, ...)`:
```
parent_r[nr][nc] = r;
parent_c[nr][nc] = c;
// then recurse
```

After that the path printed perfectly from entrance to exit.

---

## Entry 6 — Testing Edge Cases, Calling It Done

Wanted to make sure the "No path exists." case actually worked before submitting. Tested with a few small mazes and eventually got one where the entrance was basically walled off. Program printed "No path exists." cleanly, no crash.

Also tested a 10x10 maze just to make sure nothing broke at a bigger size. Worked fine.

Feels good to have it working. The hardest part was honestly the parent tracking — once I understood that `printPath()` walks backward through those arrays, everything clicked.
