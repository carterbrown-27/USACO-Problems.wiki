Past contest problem from Day 1 of the 1994 International Olympiad for Informatics.

Lots of steps here.
1. Read in all room data, convert integer numbers to their binary representations.
2.  Go through rooms using a breadth-first search. When there are no more nodes to visit in a given room, find the next unvisited node. Map the data of each room's unique ID # to a new 2d array. While doing this, note the walls.
3. Go through this array to tally all the room sizes, put these in a hash map.
4.  Sort the walls based on the tiebreaking procedure (therefore the first checked of a given value will be the final answer).
5. Go through the walls and find the sum of the adjacent rooms' sizes. Make note of the biggest sum and the wall to be knocked down to achieve it.
6. Print out the results.