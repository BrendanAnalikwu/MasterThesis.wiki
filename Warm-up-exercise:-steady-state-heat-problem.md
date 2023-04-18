As a 'warm up exercise', I create a Gascoigne script to solve the 2D steady-state heat equation with a source term and zero dirichlet boundary conditions:
$$-\Delta u = f(\mathbf{x}) $$
$$\mathbf{x}\in\Omega=[0,1]^2$$
$$f(x)=\left(\sum_{n=1}^{N}A_n\sin(n\pi x_1)\right)\cdot\left(\sum_{m=1}^{M}B_m\sin(m\pi x_2)\right)$$
$$u(\mathbf{x})=0\ \text{on}\ \Gamma=\delta\Omega$$

## Weak formulation
Gascoigne, as a FEM package, requires the weak formulation of this problem.
To this end, we multiply the differential equation by a test function $\phi\in\lbrace u\ \text{smooth}|u=0\ \text{on}\ \delta\Omega\rbrace$ and integrate over the domain $\Omega$:
$$-\int_\Omega \Delta u\phi d\Omega=\int_\Omega f\phi d\Omega$$
Since $\phi\Delta u = \nabla\cdot(\phi\nabla u) - \nabla\phi\cdot\nabla u$ and by Gauss' divergence theorem, we may write
$$\int_\Omega\nabla\phi\cdot\nabla u\ d\Omega=\int_\Gamma\phi\nabla u\cdot \hat n\ d\Gamma + \int_\Omega f\phi\ d\Omega$$
The integral over the boundary disappears, since $\phi$ is zero on the boundary.
If we write the integrals as inner products of the function space over $\Omega$, we have
$$(\nabla u, \nabla\phi)=(f,\phi)$$

## Exact solution
We rewrite the right-hand side function $f$ as follows:
$$f(\mathbf{x})=\sum_{n=1}^{N}\sum_{m=1}^{M}A_nB_m\sin(n\pi x_1)\sin(m\pi x_2)$$
A natural starting point is to try solutions that are sums of $\sin(n\pi x_1)\sin(m\pi x_2)$ terms:
$$u(\mathbf{x})=\sum_{n=1}^{N}\sum_{m=1}^{M}C_{nm}\sin(n\pi x_1)\sin(m\pi x_2)$$
with
$$\Delta u(\mathbf{x})=-\sum_{n=1}^{N}\sum_{m=1}^{M}C_{nm}\pi^2(n^2+m^2)\sin(n\pi x_1)\sin(m\pi x_2).$$
If we let $C_{nm}=\frac{A_nB_m}{\pi^2(n^2+m^2)}$, the equation is solved.
Moreover, the boundary conditions are satisfied.
So
$$u(\mathbf{x})=\sum_{n=1}^{N}\sum_{m=1}^{M}\frac{A_nB_m}{\pi^2(n^2+m^2)}\sin(n\pi x_1)\sin(m\pi x_2)$$