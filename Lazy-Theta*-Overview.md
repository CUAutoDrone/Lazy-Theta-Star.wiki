Lazy Theta* is a variant of the Theta* algorithm. 


### Theta*
- Theta* is built off the A* algorithm. 

Theta* permits the parent of a vertex to be any vertex, in contrast to A*, which confines the parent of a vertex to be a visible neighbor of that vertex. The key distinction lies in how Theta* updates the g-value and parent of an unexpanded visible neighbor s′ of a vertex s in the ComputeCost procedure. Theta* introduces two paths for consideration:

- Similar to A*, Path 1 involves assessing the path from the starting point, s-start, to s, and the distance from s to s′ in a straight line.

- For the inclusion of any-angle paths, Theta* introduces Path 2. This path takes into account the journey from s-start to the parent of s and from the parent of s to s′ in a straight line. Path 2 is considered only if there is line-of-sight between s′ and the parent of s, as it is guaranteed to be no longer than Path 1, adhering to the triangle inequality. If line-of-sight exists, Theta* updates the g-value and parent of s′ based on Path 2; otherwise, it resorts to updating them using Path 1. The update occurs if the considered path proves to be shorter than the shortest path from s-start to s′ found thus far.

[Video showing demonstration of Theta*](https://youtu.be/mAaYVTedqPQ?si=A4jCDQhfdr2oN5C1)




Sources: 
Theta*: https://www.gameaipro.com/GameAIPro2/GameAIPro2_Chapter16_Theta_Star_for_Any-Angle_Pathfinding.pdf


Lazy Theta*: "Lazy Theta*: Any-Angle Path Planning and Path Length Analysis in 3D" by Alex Nash, Sven Koenig, and Craig Tovey
http://idm-lab.org/bib/abstracts/papers/aaai10b.pdf 

https://github.com/zehuilu/Lazy-Theta-with-optimization-any-angle-pathfinding



Octomap: https://youtu.be/UbR8OUqfwe0?si=cFKve85lZ2Tgp8Ub
https://github.com/margaridaCF/FlyingOctomap_code