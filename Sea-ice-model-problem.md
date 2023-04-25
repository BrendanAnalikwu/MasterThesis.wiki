## Model problem

Momentum equation:

$$\rho_\text{ice}H\partial_t\mathbf{v}=\nabla\cdot\mathbf{\sigma}-\rho_\text{ice}Hf\mathbf{e}_r\times\left(\mathbf{v}-\mathbf{v}_\text{ocean}\right)+\tau_\text{atm}+\tau_\text{ocean}(\mathbf{v})$$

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

$e=2$, $P^*=...$ and $C=...$. $\Delta_\text{min}=2\times 10^{-9}\ \text{s}^{-1}$

## Discretisation
We need both discretisation in time and in space.
First, the balance equations for $H$ and $A$ are solved.
Then, the momentum equation is solved.

The balance laws are solved using a flux-limited Taylor-Galerkin method using subcycling for each time step $t_{n-1}\rightarrow t$.
...

The momentum equation is solved using a simple implicit Euler method.
with the implicit Euler method, we employ the discretised derivative with respect to time: $\frac{\mathbf{v}^n-\mathbf{v}^{n-1}}{k}$, where $\mathbf{v}^n$ is unknown and $k$ is the time step.
Therefore, we use a Newton method to find $\mathbf{v}^n$.

First, we write the equation in the weak formulation $A(\mathbf{v}^n,\mathbf\phi)=F(\mathbf\phi)$:

$$F(\mathbf\phi)=(\rho_\text{ice}H^n\mathbf{v}^{n-1},\mathbf\phi) + k(\mathbf\tau(t_n),\mathbf\phi)+k(f_c{\mathbf{e}_r} \times {\mathbf{v}_\text{ocean}}, \mathbf{\phi})$$

and 

$$A(\mathbf{v}^n,\mathbf\phi)=(\rho_\text{ice}H^n\mathbf{v}^n,\mathbf\phi) + k(f_c\mathbf{e}_r\times\mathbf{v}^n,\mathbf\phi) + k(\mathbf\sigma^n,\nabla\mathbf\phi)-k(\mathbf\tau_\text{ocean}(t_n,\mathbf{v}^n),\mathbf\phi)$$

For each time step, we set the initial value of the momentum at $t_n$ to the result of the previous step at $t_{n-1}$: $\mathbf{v}^{n,(0)}=\mathbf{v}^{n-1}$.
Then, we compute the $\mathbf{v}^{n,(l)}$ using the Newton step $\mathbf{v}^{n,(l)}=\mathbf{v}^{n,(l-1)}-\frac{f(\mathbf{v}^{n,(l-1)})}{f'(\mathbf{v}^{n,(l-1)})}$,
where $f(\mathbf{v}^{n,(l-1)})=A(\mathbf{v}^{n,(l-1)},\mathbf\phi)-F(\mathbf\phi)$.
Then, $f'(\mathbf{v}^{n,(l-1)})=A'(\mathbf{v}^{n,(l-1)})(\cdot,\mathbf\phi)$, where $A'$ is the Gâteaux derivative in the point $\mathbf{v}^{n,(l-1)}$.
It follows that for each iteration of the Newton method, we solve
$$A'(\mathbf{v}^{n,(l-1)})(\mathbf{v}^{n,(l)}-\mathbf{v}^{n,(l-1)},\mathbf{\phi})=F(\mathbf\phi)-A(\mathbf{v}^{n,(l-1)},\mathbf\phi),$$
or when using $\mathbf{w}^{n,(l)}=\mathbf{v}^{n,(l)}-\mathbf{v}^{n,(l-1)}$:
$$A'(\mathbf{v}^{n,(l-1)})(\mathbf{w}^{n,(l)},\mathbf{\phi})=F(\mathbf\phi)-A(\mathbf{v}^{n,(l-1)},\mathbf\phi),$$
after which we set
$$\mathbf{v}^{n,(l)}=\mathbf{v}^{n,(l-1)}+\mathbf{w}^{n,(l)}.$$
The Gâteaux derivative $A'(\mathbf{v})(\mathbf{w},\mathbf{\phi})$ is given by

$$A'(\mathbf{v})(\mathbf{w},\mathbf{\phi})=\left.\frac{\mathrm{d}}{\mathrm{d}s}A(\mathbf{v}+s\mathbf{w},\mathbf{\phi})\right|_{s=0}=(\rho_\text{ice}H\mathbf{w},\mathbf\phi) + k(f_c\mathbf{e}_r\times\mathbf{w},\mathbf\phi) + k(\mathbf{\sigma}'_1(\mathbf{w},\nabla\mathbf\phi) + k(\mathbf{\sigma}'_2(\mathbf{w},\nabla\mathbf\phi)-k(\mathbf\tau'_\text{ocean}(\mathbf{w}),\mathbf\phi).$$




