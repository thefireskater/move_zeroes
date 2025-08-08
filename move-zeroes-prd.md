# Product Requirements Document (PRD)
## Title: Move Zeroes — Pointer Swap Visualizer

---

## 1. Overview

**Goal**  
Build an interactive web-based visualizer that teaches users how to move all zeroes in a list to the end while preserving the order of non-zero elements. Users do this using labeled pointers, movement controls, and a swap mechanism. A target list is displayed beneath the original list for reference, and the goal is stated clearly at the top.

---

## 2. Objectives

- Allow users to interact with a list using named pointers.
- Enable left/right movement of pointers.
- Allow swapping of values at two configurable pointer positions.
- Track number of swaps.
- Display the target (solved) list based on the initial list, with zeroes moved to the end.
- Help users understand and practice the logic of the "move zeroes" problem through direct manipulation.

---

## 3. User Stories

- As a user, I want to be told what the goal of the puzzle is.
- As a user, I want to see the starting list and the target list.
- As a user, I want to move pointers and swap values to reach the goal.
- As a user, I want to see my progress and the number of swaps I’ve made.

---

## 4. Features

### a. Instructions

At the very top, display:

> **Use these controls to move all zeroes to the back (without changing the order of the other numbers).**

### b. List Display

- **Original List**: `[3, 4, 0, 1, 0, 3, 4, 0, 0, 5]`  
- **Target List**: `[3, 4, 1, 3, 4, 5, 0, 0, 0, 0]`  
- Each value displayed as a tile
- Pointer labels appear directly below the value they reference, each on a separate line

Example layout:
```
[3] [4] [0] [1] [0] [3] [4] [0] [0] [5]
     i
                    j

Target:
[3] [4] [1] [3] [4] [5] [0] [0] [0] [0]
```

### c. Pointer Management

- Buttons:
  - `Add Pointer at Start`
  - `Add Pointer at End`
- Pointers labeled sequentially: `i`, `j`, `k`, ...
- Rendered below the list on separate lines

### d. Pointer Control Panel

For each pointer, show a control block:
```
i: [←] [→]
j: [←] [→]
```

- `←` moves pointer left
- `→` moves pointer right
- Movement bounded by the list edges

### e. Swapping Mechanism

- One global swap button
- Swaps values pointed to by two selected pointers
- Dropdown selectors:
  - `Swap Pointer A:` [i ▼]
  - `Swap Pointer B:` [j ▼]
- Defaults to first two added pointers
- Clicking "Swap" performs the swap and increments the swap counter

### f. Swap Counter

- Displays: `Swaps: 0`
- Increments after each successful swap
- Resets with the list

### g. Reset Button

- Clears all pointers
- Restores the original list
- Resets swap counter

---

## 5. UI Layout

```
Instruction:
Use these controls to move all zeroes to the back (without changing the order of the other numbers).

Original:
[3] [4] [0] [1] [0] [3] [4] [0] [0] [5]
     i
                    j

Target:
[3] [4] [1] [3] [4] [5] [0] [0] [0] [0]

Pointer Controls:
i: [←] [→]
j: [←] [→]

Swap:
Swap Pointer A: [i ▼]
Swap Pointer B: [j ▼]
[Swap]   Swaps: 3

Main Controls:
[Add Pointer at Start] [Add Pointer at End] [Reset]
```

---

## 6. Technical Notes

- **Frontend**: HTML, CSS (grid/flexbox), JavaScript (Vanilla or React)
- **State**:
  - `list[]`: current array
  - `initialList[]`: used to generate `targetList[]`
  - `targetList[]`: computed version with zeroes moved to end
  - `pointers[]`: array of `{ name, index }`
  - `swapPair`: `{ pointerA, pointerB }`
  - `swapCount`: integer

---

## 7. Future Enhancements

- Highlight out-of-place tiles
- Add "Check" button to compare with target
- Timer and leaderboard
- Custom array input
- Drag-and-drop pointer control

---

## 8. Success Criteria

- Pointers appear below list values, each on a separate line
- Pointer control panel works as expected
- Swap button functions correctly
- Swap count increments and resets appropriately
- Target list is always visible and correct