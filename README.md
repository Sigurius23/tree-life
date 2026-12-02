# Life Tree

A 3D low-poly tree on a floating island that shows how balanced your life is.

- **Life areas are branches.** Each habit or task is a sub-branch with its own leaves and name label (toggle with "Habit names on/off").
- **It grows with your streak.** The trunk thickens and branches lengthen with good days; sub-branches grow as you keep a habit up.
- **Leaves brown when a habit slips**, based on the last 7 days.
- **Balance matters.** When one area dominates, the tree leans. At 0% balance a grown tree (4+ habits) falls over; a young tree only bends.
- **Seasons** follow the day count, and "Simulate a year" plays through a year of events (crunch, burnout, holidays, rough patches) with an undo.

## Run it

Open `index.html` in a browser. No build step; three.js r128 loads from jsDelivr.

On its own the app runs solo and saves to your browser (localStorage). The **shared grove**, where friends see each other's trees, water them and leave notes, only works when the page is published as a Claude artifact with the `db` and `user` capabilities.

## Versions

Every version is kept in `versions/`:

| File | What changed |
| --- | --- |
| `life-tree-v2.html` | First 3D version, falls at 0% balance |
| `life-tree-v3.html` | Fleshed out visuals |
| `life-tree-v4.html` | Real sub-branches per habit |
| `life-tree-v5.html` | Year simulation |
| `life-tree-v6-grove.html` | Shared grove with friends |
| `life-tree-v7-grove.html` | A young tree no longer falls after one habit |
| `life-tree-v8-grove.html` | Sub-branches fan out and are visible; habit labels; new habits start green |
