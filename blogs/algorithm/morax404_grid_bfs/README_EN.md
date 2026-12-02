# How Does a Game Character Find Its Way Through a Maze? Understanding Breadth-First Search with One Map

Imagine adding click-to-move controls to a maze game. To test them, you put the character in the top-left corner and click the exit at the far right of the same row. The character takes three steps to the right and stops at a wall. You can see a passage below. How can the program figure out that heading down from the start will get the character to the exit?

Try it first. S marks the start, E marks the goal, and the dark squares are walls. Each step takes you one cell up, down, left, or right. How many steps do you think it takes to reach E?

![Five-by-seven maze with the start at A1, the goal at A7, and a wall at A5 blocking the corridor to the right of the start](img/maze.png)

## 1. You found a route. Could there be a shorter one?

Go 4 steps down the left edge, 6 steps to the right along the bottom, and 4 steps up the right edge. That gets you to the goal in 14 steps.

So we know a 14-step route exists. But if someone says they found a 13-step route, how would you check? On a bigger map, say 100 × 100 cells, it would be hard to work that out by eye.

Try looking at it from another angle. Which cells can you reach in one step from the start? Which new cells can you reach in two? Keep searching one layer at a time. The first layer that reaches the goal tells you the fewest steps you need. This method is called breadth-first search, or BFS.

## 2. As the map fills with numbers, which cell does the program check first?

Label the starting cell, A1, with 0. Both B1 and A2 are one step away, so label them with 1. The program uses a queue to keep track of the cells waiting to be checked. The first cell in line gets checked first, and each newly discovered cell joins the back of the queue.

Suppose B1 enters the queue before A2. The diagram zooms in on the top-left corner of the map. Teal marks the cell being checked. Yellow marks the cells discovered during that step. The queue on the right shows who is waiting after each step, with the next cell at the left.

![Checking A1, B1, and A2 leaves the following queues in turn: B1 and A2, A2 and C1, then C1 and A3](img/queue.png)

Look at the second panel. The program has already discovered C1, so why does it check A2 next? Because A2 was already waiting when C1 joined the queue. This rule ensures that the program checks all the cells at distance 1 before it processes any at distance 2.

Now find E3 near the bottom of the map. E2 is on its left and D3 is directly above it. Both are exactly 5 steps from the start. In the left panel below, the program checks E2, sees that E3 is blank, labels it with 6, and adds it to the queue. In the right panel, the program checks D3. E3 is still waiting, but its number is already on the map.

![Checking E2 discovers E3 at distance 6. Checking D3 finds E3 already labeled and queued.](img/mark-on-entry.png)

That is why the program writes the number as soon as a cell joins the queue. If it waited until E3 reached the front, the program would see a blank cell from both E2 and D3 and would add E3 twice.

## 3. How do you trace a shortest route back from the goal?

When E3 first gets a 6, how do we know we cannot reach it in 5 steps? Suppose a 5-step route really existed. After 4 steps, the character would have to be standing next to E3. When the program checked that neighboring cell, it would discover E3 and label it with 5. But the program finished checking every cell labeled 4 while E3 was still blank. It only discovered E3 when it checked E2. So 6 is the fewest steps needed to reach E3.

Let the search cover the whole map and the goal at A7 gets a 14. Start there and keep moving to a neighboring cell whose number is exactly one lower. It takes 14 steps to get back to 0. Reverse that sequence and you have a shortest route from the start to the goal.

![Two distance maps showing different 14-step routes in teal. The top route follows the outer edge; the bottom route passes through C3 and C5.](img/routes.png)

Trace the teal routes backward. They split at C7, labeled 12. In the top map, take the 11 below you. In the bottom map, take the 11 to your left. Both routes meet again at E5, labeled 8. At E3, labeled 6, you have another choice. You can take the 5 above you or the 5 to your left. Either choice gets you back to the start. With two independent choices at each of the two forks, the maze has four shortest routes in all.

## Putting it together

Think back to that first click. Even if the program checks the passage on the right first, the cell below the start is still in the queue. The search continues when its turn comes. On this map, moving one cell always takes one step. Because BFS explores one layer at a time, the first number it writes on a cell is the fewest steps needed to reach it. That number also tells the program that the cell has already been added to the queue.

Finally, start at the 14 on the goal cell. At each step, move to a neighboring cell whose number is exactly one lower, until you reach 0 at the start. Reverse that route and the character can reach the exit in 14 steps.
