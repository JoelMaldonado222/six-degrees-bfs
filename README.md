# Six Degrees (BFS)

Finds the shortest chain of shared films connecting two actors, using breadth-first search over IMDb data. CS50 AI Week 0.

## How it works

People are states and movies are actions. BFS explores the graph level by level, so the first path found to the target is guaranteed to be the shortest. A queue frontier holds unexplored nodes, an explored set prevents revisiting people, and the goal is checked as neighbors are added rather than when they are popped, which cuts a full level of expansion off the search.

## Run it

    python degrees.py small
    python degrees.py large

Datasets are excluded from this repo. Download them from the CS50 AI course distribution code.
