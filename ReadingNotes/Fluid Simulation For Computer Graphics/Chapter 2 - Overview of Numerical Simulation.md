## Chapter 2: Overview of Numerical Simulation 
The NS equation with no viscosity is the following:
$$
 \begin{aligned}
   \frac{\partial \vec{u}}{\partial t} + \vec{u}\cdot \nabla \vec{u} +
     \frac{1}{\rho} \nabla p &= \vec{g}  \\
   \nabla \cdot \vec{u} &= 0
 \end{aligned}
$$
We can split the NS equation into sub equations to solve:
1. Use forward Euler to discretize we get the following (notice we use pressure at time $n+1$ by choice to for the pressure to make new velocity incompressible) : $$ u^{n+1} = \underbrace{\underbrace{u^n - \Delta t (u^n \nabla) u^n}_{w^n_1} + \Delta t\vec{g}}_{w^n_2} +
     \frac{\Delta t}{\rho} \nabla p^{n+1}  $$
 2. We can now split the equations as the following and their forms correspond to solving a different set of PDEs 
 $$ \begin{aligned}
       &\text{Advection equation} && && \\
	   w^n_1 &= u^n - \Delta t (u^n \nabla) u^n   &&\Rightarrow \frac{w^n_1 - u^n}{\Delta t} + (u^n\nabla)u^n = 0 &&\Rightarrow \frac{Dw^n_1}{Ds} = 0 ,   \text{ (where }w^{n-1}_1 = u^n ) \\
	  &\text{Body force} && && \\
	  w^n_2 &= w^n_1 + \Delta t \vec{g}  &&\Rightarrow \frac{w^n_2 - w^n_1}{\Delta t} = \vec{g}  &&\Rightarrow \frac{\partial w_2}{\partial t} = \vec{g},   \text{ (where }w^{n-1}_2 = w^n_1 )\\
	  &\text{Pressure projection} && && \\
	  u^{n+1} &= w^n_2 + \frac{\Delta t}{\rho}\nabla p^{n+1}  &&\Rightarrow \frac{u^{n+1} - w^n_2 }{\Delta t} = \frac{1}{\rho}\nabla p^{n+1}  &&\Rightarrow \frac{\partial u }{\partial t} = \frac{1}{\rho}\nabla p, (\text{where }u^n = w^n_2)\\
 \end{aligned}$$

The subproblem PDEs are Advection, Body forces, Pressure Projection(Incompressibility). Note that we have $\nabla \cdot \vec{u} = 0$  divergence free as condition for the last equation the pressure projection. 

### **Algorithm**:
1. Start with divergence-free velocity field $\vec{u}^0$
2. For time step $n = 0, 1, 2, \ldots$
	1. Determine ${\Delta t}$ to go from $t_n$ to $t_{n+1}$
	2. Let $\vec{u}^A = \text{advect}(\vec{u}^n, \Delta t, \vec{u}^n)$
	3. Let $\vec{u}^B = \vec{u}^A + \Delta t \vec{g}$
	4. Set $\vec{u}^{n+1} = \text{project}(\Delta t, \vec{u}^B)$


### How to choose $\Delta t$
1. Clamp $\Delta t = t_{\text{frame}} - t_n$ if $\Delta t$ goes past and flag that we hit the end of a frame

### Grids
Use Marker-and-Cell (MAC) method which is a staggered grid.
The pressure samples and velocity samples are staggered, velocity are sampled by its normal component at the center of each face

![[Pasted image 20261115171218.png|373]]

Sample quantity's gradient $\partial q / \partial x$ at $x_i$ faces the following problems:
	- forward/backward difference is directional biased $(q_{i+1} - q_{i}) / \Delta t$ and of order $O(\Delta x)$
	- central difference $(q_{i+1} - q_{i-1})/2\Delta t$  of order $O(\Delta x^2)$ it ignores the sample point $q_i$ which makes the null space non trivial. 
Stagger grid solves the problem by making $$\frac{\partial q}{\partial x}_i \approx \frac{q_{i + 1/2} - q_{i - 1/2}}{\Delta x}$$ 
This is both $O(\Delta x^2)$ and unbiased. The downside is, we will need to sample by some interpolation(averaging) when we try to get the staggered value.

#### Implementation definition
$$ \begin{aligned}
	  p(i, j, k) &= p_{i,j,k},  \qquad &&shape(p) = nx \times ny \times nz \\
	  u(i, j, k) &= u_{\frac{i-1}{2}, j, k}  \qquad &&shape(u)=(nx + 1) \times ny \times nz \\
	  v(i, j, k) &= v_{i, \frac{j-1}{2}, k} \qquad &&shape(v)=ny \times  (ny + 1) \times nz \\
	  w(i, j, k) &= w_{i, j, \frac{k-1}{2}} \qquad &&shape(w)=nx \times ny \times (nz + 1) \\
  \end{aligned}
$$**Misc**: 
**Dynamic sparse grid** 
1. When the fluid region changes a lot
2. 3D coordinate not local in memory causes page faults/cache misses
3. Save memory by using optimal region for the fluid

2, 3 solved by Parse Blocked Grids (TODO: Add a paper ref)

**Tips**:
Always prototype for 2D or 1D before going 3D for a solver
