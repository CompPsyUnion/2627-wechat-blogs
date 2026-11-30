# How Does a Game Character Find Its Way Through a Maze? Understanding Breadth-First Search with One Map

You start in the top-left corner of the map. The goal is on the same row, to your right. If your character always moves closer to the goal, it will take three steps to the right and hit a dead end.

Take a look at the map below. S is the start, E is the goal, ■ is a wall, and · is an open cell. You can move one cell at a time: up, down, left, or right. Each move counts as one step. How many steps do you think it takes to get from S to E?

| Row / Column | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A | S | · | · | · | ■ | · | E |
| B | · | ■ | ■ | ■ | ■ | ■ | · |
| C | · | · | · | ■ | · | · | · |
| D | · | ■ | · | ■ | · | ■ | · |
| E | · | · | · | · | · | · | · |

## 1. You found a route. Could there be a shorter one?

Go 4 steps down the left edge, 6 steps to the right along the bottom, and 4 steps up the right edge. That gets you to the goal in 14 steps.

So we know a 14-step route exists. But if someone says they found a 13-step route, how would you check? On a bigger map, say 100 × 100 cells, it would be hard to work that out by eye.

Try looking at it from another angle. Which cells can you reach in one step from the start? Which new cells can you reach in two? Keep searching one layer at a time. The first layer that reaches the goal tells you the fewest steps you need. This method is called breadth-first search, or BFS.

## 2. As the map fills with numbers, which cell does the program check first?

Label the starting cell, A1, with 0. Both B1 and A2 are one step away, so label them with 1. The program uses a queue to keep track of the cells waiting to be checked. The first cell in line gets checked first, and each newly discovered cell joins the back of the queue.

Suppose B1 enters the queue before A2. Here are the first three steps of the search:

| Cell just checked | Newly discovered cells | Queue after the check (front on the left) |
| --- | --- | --- |
| A1, distance 0 | B1 and A2, both labeled 1 | B1 → A2 |
| B1, distance 1 | C1, labeled 2 | A2 → C1 |
| A2, distance 1 | A3, labeled 2 | C1 → A3 |

Look at the second row. The program has already discovered C1, so why does it check A2 next? Because A2 was already waiting when C1 joined the queue. This simple rule ensures that the program checks all the cells at distance 1 before it processes any at distance 2.

Now look at E3 near the bottom of the map. E2 is on its left and D3 is directly above it. Both are exactly 5 steps from the start. When the program checks E2, it sees that E3 is still blank. It immediately labels E3 with 6 and adds it to the queue. By the time the program checks D3, E3 is still waiting, but its number is already on the map. The program can tell that E3 has already joined the queue.

That is why the program writes the number as soon as a cell joins the queue. If it waited until E3 reached the front, the program would see a blank cell from both E2 and D3 and would add E3 twice.

## 3. How do you trace a shortest route back from the goal?

When E3 first gets a 6, how do we know we cannot reach it in 5 steps? Suppose a 5-step route really existed. After 4 steps, the character would have to be standing next to E3. When the program checked that neighboring cell, it would discover E3 and label it with 5. But the program finished checking every cell labeled 4 while E3 was still blank. It only discovered E3 when it checked E2. So 6 is the fewest steps needed to reach E3.

Once the search has covered the whole map, the numbers look like this. Find the goal at A7 and try tracing a route backward.

| Row / Column | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A | **0** | 1 | 2 | 3 | ■ | 15 | **14** |
| B | 1 | ■ | ■ | ■ | ■ | ■ | 13 |
| C | 2 | 3 | 4 | ■ | 10 | 11 | 12 |
| D | 3 | ■ | 5 | ■ | 9 | ■ | 11 |
| E | 4 | 5 | 6 | 7 | 8 | 9 | 10 |

Start at the 14 in A7. Each time you move, choose a neighboring cell whose number is exactly one lower. It takes 14 steps to get back to 0. Reverse that sequence and you have a shortest route from the start to the goal.

At C7, labeled 12, the route splits. There is an 11 to your left and another 11 below you. Which way should you go? Either works: the two routes meet again at E5, labeled 8. Keep tracing backward until you reach the 6 at E3. Here you get another choice. You can take the 5 above you or the 5 to your left. Both lead back to the start.

Think back to the maze at the beginning. You took 14 steps around the outside. Your friend turned partway through and also took 14 steps. You both found a shortest route. With two choices at each of the two forks, this map has **4 shortest routes** in total.
