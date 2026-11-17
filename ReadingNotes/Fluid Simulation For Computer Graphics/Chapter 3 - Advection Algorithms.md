We are now solving the advection equation $Dq/Dt = 0$.  In discrete form, $$ q^{n+1} = \text{advect}(\vec{u}, \Delta t, q^n)$$
Forward Euler is unconditionally unstable while other stable numerical method cannot make null space only 0. (it will get strange high frequency wiggles). Semi-Lagrangian avoids this issue. 

## Semi-Lagrangian

At particle at time $t_n$ and location $x_A$ with quantity $q^n_A$  travels to location $x_B$ at time $t_{n+1}$
Then $q^{n+1}_B = q^{n}_A$ 

To figure out $q_A^n$, we need to find $x_A$  by the usual dynamic ODE $d\vec{x}/dt  = \vec{u}(\vec{x})$, we can do backward Euler in time 
$$ \vec{x}_A = \vec{x}_B - \Delta t  \vec{u}(\vec{x}_B) $$or more sophisticated **2nd order Runga Kutta**. $$ \begin{aligned} 
\vec{x}_{\text{mid}} &= \vec{x}_B - \frac{1}{2}\Delta t \vec{u}(\vec{x}_B) \\
\vec{x}_{\text{A}} &= \vec{x}_B - \Delta t \vec{u}(\vec{x}_{\text{mid}})
\end{aligned}$$
Now we have $\vec{x}_A$,  we can get sample at time $t_n$ to get $q^n_A$ , so  $$q_B^{n+1} = q_A^n = \text{interpolate}(q^n, x_A)$$Note that in practice, we will need to advect the velocity field as well. They are stored in staggered grid, so we will need to sample them.

For example, In 1 dimension, $x_A = x_i - \Delta t u$, and if $x_A \in [x_j, x_{j+1}]$ , the interpolation would be $$q^{n+1}_i = (1 - \alpha) q_j^n + \alpha q_{j+1}^n  \qquad \text{ where } \alpha = \frac{x_A - x_j}{x_{j+1} - x_j}$$
The interpolation here is averaging which smooth out sharp features (**diffusing**/**dissipating**) them.

Using **Backward error analysis**,  in 1D case,  we have
$$ \frac{\partial q}{\partial t} + u \frac{\partial q }{\partial x} = 0 \qquad \Rightarrow \qquad q^{n+1}_i = \frac{\Delta t u}{\Delta x} q_{i-1}^n + (1 - \frac{\Delta t u}{\Delta x}) q^n_i = q^n_i - \Delta t u \frac{q^n_i - q^n_{i-1}}{\Delta x} $$
We substitute in the Taylor expansion of $q^n_{i-1} = q^n_i -  (\partial_x q)^n_i \Delta x + (\partial_{xx} q)^n_i \Delta x^2 / 2 + O(\Delta x^3)$
We get $$ q^{n+1}_i = q^n_i - u \Delta t  (\partial_x q)^n_i + u \Delta t  \Delta x (\partial_{xx} q)^n_i + O(\Delta x^2)$$
This is exactly the forward Euler applied to the modified PDE: $$ \partial_t q + u \partial_x q = \underbrace{u\Delta x \partial_{xx} q}_{\text{emulates viscosity}}$$
This is called **Numerical diffusion(viscosity)**. It goes to 0 as $\Delta x$ shrinks. It is not good for inviscid fluid and we can't make this infinitely small.

### Reducing Numerical diffusion
Instead of linear interpolation, we use cubic interpolation with Lagrange polynomial. 
The cubic polynomial $q(s)$ passes through $\{(x_j, q_j) | j = i-1, i, i + 1, i + 2 \}$ such that $q(0) = q_i,  \quad q(1) = q_{i+1}$

Then $$ \begin{aligned} 
     q \approx  q(s) &=(-s/3 + s^2/2 - s^3/6)q_{i-1} \\ 
     &+ (1-s^2 + (s^3-s)/2)q_i \\
     &+ (s+ (s^2-s^3)/2)q_{i+1} \\ 
     &+ (s^3/6-s/6) q_{i+2}
\end{aligned}$$
As we can see for this triangle initial signal moving to the left, after many time steps, cubic interpolation can still retain the sharp feature.
[[Chapter 3 - Advection Algorithms#Diffusion Interpolation Comparison Source]]

![[Pasted image 20261117211516.png]]

In 2D/3D, we can do bicubic or tri-cubic interpolation, $q(s, t)$,  $q(s, t, r)$ respectively by contracting along x-axis, then y-axis, then z-axis.
$$
   \begin{aligned}
	   q(s) &= \sum_{a=-1}^2 w_a(s)q_a \quad &\text{(1D)}\\
	   q(s, t) &= \sum_{a=-1}^2\sum_{b=-1}^2 w_a(s)w_b(t)Q_{ab} \quad &\text{(2D)} \\
	   q(s, t, r) &= \sum_{a=-1}^2\sum_{b=-1}^2\sum_{c=-1}^2 w_a(s) w_b(t)w_c(r)Q_{abc} \quad &\text{(2D)} 
   \end{aligned}
$$
**Important**: Cubic interpolation has a negative dip but usually not to cause instability. If you find negative undesirable clamp it to 0.





#### Diffusion Interpolation Comparison Source
```python
import numpy as np
import matplotlib.pyplot as plt

# Move a triangle signal of q starting at 0 by constant velocity field. 

SIMULATE_STEPS = 1000  # number of time steps to simulate
GRID_SIZE = 200  # number of grid points   

def linear_interpolate(q, x):
    # find x's interval
    j = int(np.floor(x))
    return (1 - (x-j)) * q[j] + (x-j) * q[j+1]


def cubic_interpolate(q, x):
    # find x's interval
    j = int(np.floor(x))
    s = (x - j) # alpha factor
    
    return s * (-1/3.0 + s/2.0 - s**2/6.0) * q[j-1] + \
           (1 - s**2 + s**3/2.0 - s/2.0) * q[j] + \
           s * (s - s**2 + 2)/2.0 * q[j+1] + \
           s * (s**2 - 1)/6.0 * q[j+2]


# Semi-Lagrangian method for moving the triangle signal
def semi_lagrangian(original_q, u, dt, use_linear=True):
    q = original_q.copy()  # q^{n+1}
    q_prev = q.copy()  # q^{n}
    for _ in range(SIMULATE_STEPS):
        for x in range(1, len(q) - 2):
            # To update ith q find where the signal came from dt ago
            x_old = x - u * dt
            # clamp the index to be within bounds
            x_old = max(0, min(len(q) - 1, x_old))
            if use_linear:
                q[x] = linear_interpolate(q_prev, x_old)
            else:
                q[x] = cubic_interpolate(q_prev, x_old)
        q_prev = q.copy()
    return q

def main():
    u = 0.1  # constant velocity field
    dt = 0.8 # time step

    # Grids are spaced by 1, the simulation domain is from 0 to 1000
    q = np.array(np.zeros((GRID_SIZE,)))

    # initialize the triangle signal
    q[2:20] = np.linspace(0, 1, 18)
    q[20:38] = np.linspace(1, 0, 18)

    q_linear = semi_lagrangian(q, u, dt, use_linear=True)
    q_cubic = semi_lagrangian(q, u, dt, use_linear=False)
    
    plot_signals(q, q_linear, q_cubic, u, dt)

def plot_signal(q, label):
    peak_index = np.argmax(q)
    lb = max(0, peak_index-50)
    ub = min(len(q), peak_index+50)
    plt.plot(np.arange(lb, ub), q[lb:ub], label=label)
    plt.xlabel('Signal Posistion')
    plt.ylabel('Amplitude')

def plot_signals(q_original, q_linear, q_cubic, u, dt):
    fig, axes = plt.subplots(1, 2, figsize=(10, 5))
    fig.suptitle('Triangle Signal Semi-Lagrangian Diffusion', fontsize=16)
    plt.subplot(1, 2, 1)
    plot_signal(q_original, 'Original Signal')
    plt.title('Original Signal at t=0')
    plt.subplot(1, 2, 2)
    plot_signal(np.roll(q_original, round(u * dt * SIMULATE_STEPS)), 
	    'Shifted Original Signal')
    plot_signal(q_linear, 'Linear Interpolation')
    plot_signal(q_cubic, 'Cubic Interpolation')
    plt.title(f'Smoothing effect after {SIMULATE_STEPS} steps')
    plt.legend()
    plt.grid(True)
    plt.show()


main()
```