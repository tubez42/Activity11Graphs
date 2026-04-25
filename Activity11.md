# Activity 11 Graphs

## 1.Explain with the help of an example "Why Dijkstra's algorithm fails on negative weights"

  The problem with negative weights is that with negative weights a shorter path may be discovered after a node has already been finalzied, thus no longer creating the shortest path.

###  Take this directed graph:
  <img width="299" height="243" alt="image" src="https://github.com/user-attachments/assets/1056002b-a6a8-4490-a07f-bde8104f184d" />
The edge weights are:

A->B = 1

B->D = 2

D->C = -6

A->C = 4

### Lets start at Node A and try to visit C:

A = 0

B = ∞

C = ∞

D = ∞

### Visit A and update the neighbors

A = 0

B = 1

C = 4

D = ∞

B has a smaller edge weight than C so we'll visit B next.

### Visit B and update the neighbors
A = 0

B = 1

C = 4

D = 1 + 2 = 3

D has a shorter distance than C so now well visit D.
### Visit D  which has a distance of 3

C = 3 + (-6) = -3

C was previously reachable by a distance of 4 but now we have found a better path. Dijkstra's algorithm would have cast the distance of C to 4 and would be unable to change it since the node has already been visisted.






  
