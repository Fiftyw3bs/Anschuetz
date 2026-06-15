## Landmass Counter Overview

We have a 2D grid where each cell is either:
- Water (`.`)
- Land (any other character)

Two land cells belong to the same landmass if they are 8‑directionally connected (horizontally, vertically, or diagonally).

The goal is to count the number of distinct landmasses.

The algorithm works by labeling each land cell with an integer ID.  
Cells that belong to the same landmass get the same ID.  
IDs are assigned sequentially: 1, 2, 3, …

---

## Step 1 – Read the map

- The user provides a file path (command line or interactive).
- The program reads all lines into a `vector<string> grid`.
- `rows` = number of lines, `cols` = length of the first line.

---

## Step 2 – Create a label matrix

We create a 2D integer array `label` with the same dimensions as the grid, initially all zeros.

- `label[r][c] == 0` means either:
  - the cell is water, or
  - the cell is land but hasn’t been assigned a landmass ID yet.

- `label[r][c] > 0` means the cell is land and belongs to landmass number `label[r][c]`.

---

## Step 3 – Scan for unlabeled land cells

We loop over every cell `(r, c)` in row‑major order:

```cpp
if (grid[r][c] == '.') continue;      // water – ignore
if (label[r][c] != 0) continue;       // already labeled – ignore
```

When we find a land cell that is still unlabeled (label = 0), we have discovered a new landmass.

---

## Step 4 – Label a new landmass by repeated full‑grid scans

Suppose this is the k‑th landmass we’ve found (so `landmassCount` becomes `k`).  
We set:

```cpp
landmassCount++;          // e.g., from 2 to 3
int currentId = landmassCount;   // currentId = 3
label[r][c] = currentId;
```

Now we want to give the same `currentId` to every land cell that is connected (8‑directionally) to this starting cell.

We do this with an iterative method:

1. Set a flag `changed = true`.
2. While `changed` is true:
   - Set `changed = false`.
   - Scan every cell in the grid.
   - If a cell’s label already equals `currentId`, look at all 8 neighbours.
   - If a neighbour is land (`grid != '.'`) and its label is still 0 (unlabeled), set its label to `currentId` and set `changed = true`.
3. Repeat until a full scan finds no new cells to label.

Because each scan can propagate the label only one step further (like a wave), after enough scans the entire connected component will be filled.  
The loop stops when no new cells are found in an entire pass.

---

## Step 5 – Why this works (even though it’s crude)

- The starting cell gets the new ID.
- On the first scan, all land neighbours (8 directions) of that starting cell get the ID.
- On the second scan, the neighbours of those neighbours get the ID, and so on.
- This is effectively a breadth‑first expansion without an explicit queue – but we re‑scan the whole grid repeatedly instead.
- Because the grid is finite (80×50), the number of scans needed for one landmass is at most the diameter of that landmass (in grid steps).  
  In the worst case, a landmass could snake across the entire grid, requiring up to ~80 scans.

---

## Step 6 – Continue scanning for the next landmass

After the inner `do-while` loop finishes, the current landmass is fully labeled.  
The outer `for` loops continue to the next cell `(r, c)`.  
If that cell is land but already has a label (because it was part of the previous landmass), we skip it.  
If we encounter another unlabeled land cell, we start labeling landmass #(k+1).

---

## Step 7 – Output the count

After scanning every cell, `landmassCount` holds the total number of distinct landmasses.

---

## Example walkthrough

Map (3×3, `X` = land, `.` = water):

```
X X .
X . .
. . X
```

Initial label matrix (all zeros):

```
0 0 0
0 0 0
0 0 0
```

Start at (0,0) – unlabeled land → new landmass `id = 1`.

Set `label[0][0] = 1`.

Scan 1 (full grid):
- Cells with label 1: (0,0)  
  Neighbours: (0,1) land & label 0 → set to 1.  
  (1,0) land & label 0 → set to 1.  
  (1,1) water – ignore.  
  Changed = true.

Scan 2:
- Cells with label 1: (0,0), (0,1), (1,0)  
  From (0,1): neighbour (1,1) water, (1,2) out of bounds, etc.  
  From (1,0): neighbour (1,1) water, (2,0) out of bounds.  
  No new cells found → changed = false → exit loop.

Now labels:

```
1 1 0
1 0 0
0 0 0
```

Continue outer loop:
- (0,2) is water → skip.
- (1,1) is water → skip.
- (1,2) water → skip.
- (2,0) water → skip.
- (2,1) water → skip.
- (2,2) land & label 0 → new landmass `id = 2`.

Set `label[2][2] = 2`.

Scan (inner loop for id=2):
- Check neighbours of (2,2): all water or out of bounds → no new cells.  
  Stop.

Final labels:

```
1 1 0
1 0 0
0 0 2
```

Two distinct IDs → 2 landmasses.

---

## Complexity

- Time: O(L × N × (rows × cols)) where L = number of landmasses, N = maximum diameter of a landmass.  
  For 80×50 and typical random maps, this runs in milliseconds.
- Space: O(rows × cols) for the label matrix – negligible.

### Note: 

For more efficiency, a Union-Find data structure may be utilized, in which case, the time complexity becomes:

Let R = number of rows (≤ 80), C = number of columns (≤ 50), and N = number of land cells (N ≤ R·C ≤ 4000).

- Reading the grid – O(R·C) to read all characters from the file.
- Collecting land cells – O(R·C) scanning every cell once.
- Union‑Find initialisation – O(N) to set up parent and rank arrays.
- Processing unions – For each land cell, we check 8 neighbours. Each neighbour check does:
  - Two `unordered_map` lookups (O(1) average).
  - If both are land, a `union` operation which calls `find` twice.
  - `find` uses path compression, giving nearly constant amortised time: O(α(N)), where α(N) is the inverse Ackermann function (≤ 4 for all practical N).
  - Therefore, the total for all neighbours is O(8·N·α(N)) = O(N·α(N)).
- Counting distinct roots – O(N·α(N)) to call `find` on each cell and insert into a set.

Since N ≤ R·C, the overall time complexity is:

O(R·C · α(R·C))

For the given maximum size (80×50 = 4000 cells), this is effectively linear – the α factor is negligible.