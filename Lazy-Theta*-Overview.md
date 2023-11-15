Lazy Theta* is a variant of the Theta* algorithm. 


### Theta*
- Theta* is built off the A* algorithm. 

Theta* permits the parent of a vertex to be any visible vertex, in contrast to A*, which confines the parent of a vertex to be a visible _neighbor_ of that vertex. The key distinction lies in how Theta* updates the g-value and parent of an unexpanded visible neighbor s′ of a vertex s in the ComputeCost procedure. Theta* introduces two paths for consideration:

- Similar to A*, Path 1 involves assessing the path from the starting point, s-start, to s, and the distance from s to s′ in a straight line.

- For the inclusion of any-angle paths, Theta* introduces Path 2. This path takes into account the journey from s-start to the parent of s and from the parent of s to s′ in a straight line. Path 2 is considered only if there is line-of-sight between s′ and the parent of s, as it is guaranteed to be no longer than Path 1, adhering to the triangle inequality. If line-of-sight exists, Theta* updates the g-value and parent of s′ based on Path 2; otherwise, it resorts to updating them using Path 1. The update occurs if the considered path proves to be shorter than the shortest path from s-start to s′ found thus far.

Pseudocode for Theta*:

ComputeCost(s, s’)

     if lineofsight(parent(s), s’)then

          /* Path 2 */

          if g(parent(s)) + c(parent(s), s’) < g(s’)then

          parent(s’) := parent(s);

          g(s’) := g(parent(s)) + c(parent(s), s’);

     else

          / * Path 1 */

          if g(s) + c(s, s’)< g(s’)then

          parent(s’) := s;

          g(s’) := g(s) + c(s, s’);

end


[Video showing demonstration of Theta*](https://youtu.be/mAaYVTedqPQ?si=A4jCDQhfdr2oN5C1)


***


### Lazy Theta*

- for use in 3D environments: Theta* can be applied to 3D, but it performs more line-of-sight checks than necessary
- Lazy Theta* uses lazy evaluation to perform only one line-of-sight check per expanded vertex (but with slightly more expanded vertices). 

- assume s' and parent(s') have a line of sight: choosing path 2 and postponing the line-of-sight check. Before enlarging s', uses SetVertex(s) to check for line of sight. If line of sight, continue! 
- If there's no line of sight, use Path 1. 

- optimal tradeoff between the amount of line-of-sight tests and runtime on the one hand, and path length on the other

Pseudocode:

 SetVertex(s)

   if NOT lineofsight(parent(s), s) then

     /* Path 1*/

     parent(s) :=

     argmins′∈nghbrvis (s)∩closed(g(s′) + c(s′, s));

     g(s) := mins′∈nghbrvis (s)∩closed(g(s′) + c(s′, s));

 end

 ComputeCost(s, s’)

   /* Path 2 */

   if g(parent(s)) + c(parent(s), s′) < g(s′) then

     parent(s′) := parent(s);

     g(s′) := g(parent(s)) + c(parent(s), s′);

 end

Sources: 
Theta*: https://www.gameaipro.com/GameAIPro2/GameAIPro2_Chapter16_Theta_Star_for_Any-Angle_Pathfinding.pdf


Lazy Theta*: "Lazy Theta*: Any-Angle Path Planning and Path Length Analysis in 3D" by Alex Nash, Sven Koenig, and Craig Tovey
http://idm-lab.org/bib/abstracts/papers/aaai10b.pdf 

https://github.com/zehuilu/Lazy-Theta-with-optimization-any-angle-pathfinding



Octomap: https://youtu.be/UbR8OUqfwe0?si=cFKve85lZ2Tgp8Ub
https://github.com/margaridaCF/FlyingOctomap_code