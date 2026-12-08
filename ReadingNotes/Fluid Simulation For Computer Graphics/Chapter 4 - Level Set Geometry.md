
Motivation: 
1.  When is a point inside a solid ?
2.  What is the closest point on some surface to our current point ?
3.  How to extrapolate values from one region to another

Solution: Level set method. The right approach is implicit surfaces

### Signed Distance Function (SDF)
Define a scalar field $\phi$  on a surface $\Gamma$ where $d(x, \Gamma) = \min_{p\in \Gamma} ||x - p||$
$$
\phi(x)=
\begin{cases}
-\,d(x,\Gamma), & x \text{ inside the surface},\\
0, & x \in \Gamma,\\
d(x,\Gamma), & x \text{ outside the surface}.
\end{cases}
$$
$\Gamma$ also called **zero isocontour** of $\phi(x)$ because $\phi$ is the same everywhere

#### Property I: Unit length gradient on surface

$$ ||\nabla \phi(x)|| = 1  \qquad \text{everywhere as long as its differentiable} $$
This is the **Eikonal equation** 

**Intuition**: Consider the Taylor expansion of $\phi$ around $x$ on the surface along the unit normal $\vec{n}$  by  $\epsilon$ 
$$ \phi(x + \epsilon \vec{n} ) = \nabla \phi(x) \cdot \epsilon \vec{n} + O(\epsilon^2)$$ Since $\phi$ should produce the distance to $x$, so we want $|| \phi(x + \epsilon \vec{n} ) ||  \approx \epsilon$ which means $\nabla \phi (x)$ has to be unit normal.  If we displace the surface by $\epsilon$, we get a new shell and apply the same expansion, it is intuitive to see it has unit gradient everywhere. 
#####  Note: this argument is for intuition only, it fails for **medial axis** because the closest point is not unique $\phi$ is not smooth )

**Implication**: we can break the fluid velocity into normal component and tangential component using the gradient as surface normal near the surface

**Implication**:  Eikonal equation + appropriate boundary condition + flow condition defines the SDF

#### Property II: Direction 
Note that gradient is steepest ascent, so for points outside the surface, $-\nabla \phi$ points to the closest point on the surface, and for points inside the surface, $\nabla \phi$ points to the surface. On the surface, $\nabla \phi$ is the unit normal pointing outward.

#### Property III: Laplacian of SDF at surface is mean curvature
Example:  SDF for a sphere with radius $R$ centered at origin is $\phi(x) = ||x||  - R$ .  $\nabla \phi (x) = \frac{x}{||x||}$ and the laplacian $\nabla^2 \phi(x) = 2 / ||x||$  is $2/R$ on the surface:  the mean curvature of the sphere.


### Level Set Method
SDF is hard to derived analytically from mesh. So we use level set method which stores the signed distance directly on a grid like other fluid variables.  We get $\phi(x)$ by interpolating from surrounding grid points.  **Level set of a piece of geometry is the distance grid lattice we compute**

#### Two computation approaches:
1. **from Distance to points**:  we use this when we know the geometry (e.g. the mesh)
2. **from PDE like Eikonal equation**:  we use this when the geometry isn't explicitly (e.g. zero contour of a function  $x^2/a^2 + y^2/b^2 - 1 = 0$)


#### Distance to Points Algorithms
Compute SDF to a set of points:

Fast marching method  $O(n\log n)$
```
set all phi[i, j, k] = MAX_FLOAT
set all closest[i, j, k] = UNKNOWN

// Initialize known points
for all input points pe:
  find bounding box of pe (8 grid points)
  for each of the 8 grid points (i, j, k):
     if d = distance(pe, grid_point) < phi[i, j, k]:
         update phi[i, j, k] = d
         update closest[i, j, k] = pe

// Propagate distance info to all other points
min_heap enqueues all cloest points
while min_heap not empty:
   

// Dequeue from min-heap and update the distance until heap empty
```


Fast sweeping method
```
// Initialize distance[i, j, k] to MAX_FLOAT

// Sweep each axis from i = 0 to n-1 and n -1 to 0 (8 times in total)
	// Update the distance hash if it is smaller than the current value
```

