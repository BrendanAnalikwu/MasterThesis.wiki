## Model problem
Momentum equation:

$$\rho_\text{ice} H\partial_t\mathbf{v} = \nabla\cdot\mathbf{\sigma}-\rho_\text{ice}Hf_c\mathbf{e}_ r\times\left(\mathbf{v}-\mathbf{v}_ \text{ocean} \right)+\tau_\text{atm}+\tau_\text{ocean}(\mathbf{v})$$


Conservation laws:
$$\partial_t H+\nabla\cdot(H\mathbf{v})=0$$
$$\partial_t A+\nabla\cdot(A\mathbf{v})=0$$

With a no-slip boundary condition: $\mathbf{v}=0$ on $\partial\Omega$.

## Rheology

$$\mathbf{\sigma}=2\eta\dot{\mathbf\epsilon}'+\zeta\text{tr}(\dot{\mathbf\epsilon})I-\frac{P}{2}I$$

$$\eta=e^{-2}\zeta$$

$$\zeta=\frac{P}{2\Delta(\dot{\mathbf\epsilon})}$$

$$P=P^*H\exp(-C(1-A))$$

$$\Delta(\dot{\mathbf\epsilon})=\sqrt{2e^{-2}\dot{\mathbf\epsilon}:\dot{\mathbf\epsilon}+\text{tr}(\dot{\mathbf\epsilon})^2+\Delta_\text{min}^2}$$

$$\dot{\mathbf\epsilon}=\frac{1}{2}\left(\nabla \mathbf{v}+\nabla\mathbf{v}^T\right)$$

$$\dot{\mathbf\epsilon}'=\dot{\mathbf\epsilon}-\frac{1}{2}\text{tr}(\dot{\mathbf\epsilon})I$$

So all in all,

$$\mathbf\sigma=\frac{P^*H\exp(-C(1-A))}{2\Delta(\mathbf{v})}\left(2e^{-2}\begin{bmatrix}\frac{\partial v_x}{\partial x} & \frac{1}{2}\left(\frac{\partial v_y}{\partial x}+\frac{\partial v_x}{\partial y}\right) \\\ \frac{1}{2}\left(\frac{\partial v_y}{\partial x}+\frac{\partial v_x}{\partial y}\right) & \frac{\partial v_y}{\partial y} \end{bmatrix} + (1-e^{-2})\left(\frac{\partial v_x}{\partial x}+\frac{\partial v_y}{\partial y}\right)I-\Delta(\mathbf{v})I\right)$$

or

$$\mathbf\sigma=\frac{P^*H\exp(-C(1-A))}{2\Delta(\mathbf{v})}
\begin{bmatrix}
(1+e^{-2})\frac{\partial v_x}{\partial x} + (1-e^{-2})\frac{\partial v_y}{\partial y} - \Delta(\mathbf{v}) &
e^{-2}\left(\frac{\partial v_y}{\partial x}+\frac{\partial v_x}{\partial y}\right) \\\
e^{-2}\left(\frac{\partial v_y}{\partial x}+\frac{\partial v_x}{\partial y}\right) &
(1-e^{-2})\frac{\partial v_x}{\partial x} + (1+e^{-2})\frac{\partial v_y}{\partial y} - \Delta(\mathbf{v}) \end{bmatrix}$$

$$\Delta(\mathbf{v})=\sqrt{2e^{-2}\left(\left(\frac{\partial v_x}{\partial x}\right)^2+\left(\frac{\partial v_y}{\partial y}\right)^2 + \frac{1}{2}\left(\frac{\partial v_x}{\partial y}+\frac{\partial v_y}{\partial x}\right)^2\right) + \left(\frac{\partial v_x}{\partial y}+\frac{\partial v_y}{\partial x}\right)^2+\Delta_\text{min}^2}$$

$e=2$, $P^*=...$ and $C=...$ . $\Delta_\text{min}=2\times 10^{-9}\ \text{s}^{-1}$

## Discretisation
We need both discretisation in time and in space.
First, the balance equations for $H$ and $A$ are solved.
Then, the momentum equation is solved.
Solving the equation in space is done using a finite elements method.

### Finite Elements Method
The basis for our solution methods is the Finite Elements Method (FEM).
With FEM, we first write the differential equation in the weak formulation.
To do so, we first multiply the equation with an arbitrary test function in the appropriate function space.
Typically, this is the function space of sufficiently smooth functions satisfying the essential boundary conditions.
After the multiplication, we integrate the functions over the domain $\Omega$ and reduce it to the lowest order, often using Gauss' theorem.
We can then write the result as follows:
$$A(u, \phi)=F(\phi),$$
where $u$ is the solution, and $\phi$ is the test function.
Depending on the choice of time-discretisation, the operators $A$ and $F$ can also depend on the value of $u$ at the previous time step.

In the Galerkin method, we set $u=\sum_{i=1}^Na_i\phi_i$, where $N$ is the number of vertices in the discretised grid and $\phi_i$ is the piecewise linear basis function with $\phi_i(x_i)=1$ and $\phi_i(x_j)=0$ for $j\neq i$.
This leaves $N$ unknown parameters $a_1,\ldots,a_N$.
Therefore, we need $N$ equations to solve the system.
We choose $N$ test functions and require that the weak formulation holds.
Naturally, we choose the $N$ test functions from the linear basis functions and we get:
$$A\left(\sum_{i=1}^Na_i\phi_i, \phi_j\right)=F(\phi_j),\ j=1,\ldots,N.$$



### Solving the balance laws
The balance laws are solved using a flux-limited Taylor-Galerkin method using subcycling for each time step $t_{n-1}\rightarrow t$.

...


### Solving the momentum equation
The momentum equation is solved in time using a simple **implicit Euler method**.
With the implicit Euler method, we employ the discretised derivative with respect to time: $\frac{\mathbf{v}^n-\mathbf{v}^{n-1}}{k}$, where $\mathbf{v}^n$ is unknown and $k$ is the time step.
Therefore, we use a Newton method to find $\mathbf{v}^n$.

First, in order to solve the problem using **finite elements**, we write the equation in the weak formulation $A(\mathbf{v}^n,\mathbf\phi)=F(\mathbf\phi)$:

$$F(\mathbf\phi)=(\rho_\text{ice}H^n\mathbf{v}^{n-1},\mathbf\phi) + k(\mathbf\tau_ \text{atm}(t_n),\mathbf\phi)+k(\rho_ \text{ice}H^nf_c{\mathbf{e}_ r} \times {\mathbf{v}_ \text{ocean}}, \mathbf{\phi})$$

and 

$$A(\mathbf{v}^n,\mathbf\phi)=(\rho_\text{ice}H^n\mathbf{v}^n,\mathbf\phi) + k(\rho_ \text{ice}H^nf_c\mathbf{e}_ r\times\mathbf{v}^n,\mathbf\phi) + k(\mathbf\sigma^n,\nabla\mathbf\phi)-k(\mathbf\tau_ \text{ocean}(t_n,\mathbf{v}^n),\mathbf\phi)$$

For each time step, we set the initial value of the momentum at $t_n$ to the result of the previous step at $t_{n-1}$: $\mathbf{v}^{n,(0)}=\mathbf{v}^{n-1}$.
Then, we compute the $\mathbf{v}^{n,(l)}$ using the **Newton** step $\mathbf{v}^{n,(l)}=\mathbf{v}^{n,(l-1)}-\frac{f(\mathbf{v}^{n,(l-1)})}{f'(\mathbf{v}^{n,(l-1)})}$,
where $f(\mathbf{v}^{n,(l-1)})=A(\mathbf{v}^{n,(l-1)},\mathbf\phi)-F(\mathbf\phi)$.
Then, $f'(\mathbf{v}^{n,(l-1)})=A'(\mathbf{v}^{n,(l-1)})(\cdot,\mathbf\phi)$, where $A'$ is the Gâteaux derivative in the point $\mathbf{v}^{n,(l-1)}$.
It follows that for each iteration of the Newton method, we solve
$$A'(\mathbf{v}^{n,(l-1)})(\mathbf{v}^{n,(l)}-\mathbf{v}^{n,(l-1)},\mathbf{\phi})=F(\mathbf\phi)-A(\mathbf{v}^{n,(l-1)},\mathbf\phi),$$
or when using $\mathbf{w}^{n,(l)}=\mathbf{v}^{n,(l)}-\mathbf{v}^{n,(l-1)}$:
$$A'(\mathbf{v}^{n,(l-1)})(\mathbf{w}^{n,(l)},\mathbf{\phi})=F(\mathbf\phi)-A(\mathbf{v}^{n,(l-1)},\mathbf\phi),$$
after which we set
$$\mathbf{v}^{n,(l)}=\mathbf{v}^{n,(l-1)}+\mathbf{w}^{n,(l)}.$$
The Gâteaux derivative $A'(\mathbf{v})(\mathbf{w},\mathbf{\phi})$ is given by

$$A'(\mathbf{v})(\mathbf{w},\mathbf{\phi})=\left.\frac{\mathrm{d}}{\mathrm{d}s}A(\mathbf{v}+s\mathbf{w},\mathbf{\phi})\right|_ {s=0}=(\rho_ \text{ice}H\mathbf{w},\mathbf\phi) + k(\rho_ \text{ice}H^nf_c\mathbf{e}_ r\times\mathbf{w},\mathbf\phi) + k(\mathbf{\sigma}'_ 1(\mathbf{w},\nabla\mathbf\phi) + k(\mathbf{\sigma}'_ 2(\mathbf{w},\nabla\mathbf\phi)-k(\mathbf\tau'_ \text{ocean}(\mathbf{w}),\mathbf\phi).$$

The Gâteaux derivative is linear in $\mathbf{w}$

...


