A locus in the AEGIS genome without a phenotypic (i.e. reproduction or survival) effect is referred to as _neutral_. As these loci are not affected by selection on survival or reproduction rates, their evolution over time is relatively easy to model analytically, especially in the asexual case, and provides some useful predictions about the behaviour of the model over time.

Unlike with survival and reproduction loci, the _sum_ over the bits in a neutral locus has no phenotypic effect; as a result, in the absence of linkage, the evolution of each bit in the locus can be assumed to evolve independently.

Let $\mu$ denote the rate of negative $(1\rightarrow 0)$ mutations and $\nu$ the ratio of positive to negative mutations. The rate of positive $(0\rightarrow 1)$ mutations is then given by $\mu \nu$. These transition probabilities are memoryless: conditional on the state of the bit, the probability of a transition is independent of its past states. The evolution of each bit in the neutral locus can therefore be modelled as a two-state discrete-time Markov chain, with transition matrix

$$A = \begin{bmatrix}
1-\beta & \beta \\
\alpha & 1-\alpha
\end{bmatrix}$$

where $\alpha = \mu$, $\beta = \mu\nu$, the first row and column indicate state $0$ and the second row and column indicate state $1$. At generation $k$, the state distribution of the Markov chain is therefore given by

$$
\varphi_k = \varphi_0 \cdot A^k = \varphi_0 \cdot \left(\frac{1}{\alpha+\beta}
\begin{bmatrix}
\alpha & \beta \\
\alpha & \beta 
\end{bmatrix} + \frac{(1-\alpha-\beta)^k}{\alpha+\beta} 
\begin{bmatrix}
\beta & -\beta \\
-\alpha & \alpha 
\end{bmatrix}\right)
$$

where $\varphi_0 = \begin{bmatrix}1-p_0 & p_0\end{bmatrix}$ with $p_0 \in [0,1]$ is the initial state distribution. After many generations of mutation, the second term within the parentheses tends towards zero, and the Markov chain approaches its limiting distribution:

$$\zeta = 
\begin{bmatrix}\frac{\alpha}{\alpha+\beta},\frac{\beta}{\alpha+\beta}
\end{bmatrix}
$$

As a result, the expected value of the bits in a neutral locus converges over time to 

$$\mathcal{N} = \mathop{\mathbb{E}}[\text{bit value}] = 0 \cdot \frac{\alpha}{\alpha+\beta} + 1 \cdot \frac{\beta}{\alpha+\beta} = \frac{\beta}{\alpha+\beta} = \frac{\mu\nu}{\mu+\mu\nu} = \frac{\nu}{1+\nu}$$

The equilibrium mean value of neutral loci, therefore, is independent of the mutation rate, and depends only on the ratio between positive and negative mutations.

We can go further and calculate the degree to which the average value $p_k$ of the neutral locus at any generation $k$ deviates from this equilibrium value $\mathcal{N}$ (we use the notation $\begin{bmatrix}x & y\end{bmatrix}_1 = y$):

$$
\begin{align*} 
p_k & 
= \left(\varphi_k\right)_1 = \left(\varphi_0 \cdot \left(\frac{1}{\alpha+\beta} 
\begin{bmatrix}
\alpha & \beta \\
\alpha & \beta
\end{bmatrix}
+\frac{(1-\alpha-\beta)^k}{\alpha+\beta}
\begin{bmatrix}
\beta & -\beta \\
-\alpha & \alpha
\end{bmatrix}\right)\right)_1 \\\ &
= \left(\frac{1}{\alpha+\beta}\cdot
\begin{bmatrix}1-p_0 & p_0
\end{bmatrix} \cdot 
\begin{bmatrix}
\alpha & \beta \\ 
\alpha & \beta
\end{bmatrix}\right)_1 + \left(\frac{(1-\alpha-\beta)^k}{\alpha+\beta}\cdot
\begin{bmatrix}
1-p_0 & p_0
\end{bmatrix} \cdot 
\begin{bmatrix}\beta & -\beta \\
-\alpha & \alpha
\end{bmatrix}\right)_1 \\\ &
= \left(\frac{1}{\alpha+\beta}\cdot
\begin{bmatrix}\alpha & \beta
\end{bmatrix}\right)_1 + \left(\frac{(1-\alpha-\beta)^k}{\alpha+\beta}\cdot
\begin{bmatrix}(1-p_0)\beta-p_0\alpha & p_0\alpha - (1-p_0)\beta
\end{bmatrix} \right)_1 \\\ &
= \frac{\beta}{\alpha + \beta} + \frac{(1-\alpha-\beta)^k \cdot(p_0\alpha - (1-p_0)\beta)}{\alpha + \beta} 
\end{align*}
$$

$$
\begin{align*}
\Rightarrow |p_k - \mathcal{N}| & = \left|\frac{\beta}{\alpha + \beta} + \frac{(1-\alpha-\beta)^k \cdot(p_0\alpha - (1-p_0)\beta)}{\alpha + \beta} - \frac{\beta}{\alpha + \beta}\right|\\\ &
= \left|\frac{(1-\alpha-\beta)^k \cdot(p_0\alpha - (1-p_0)\beta)}{\alpha + \beta}\right| \\\ &
= \frac{1}{\alpha+\beta}\left|(1-\alpha-\beta)^k \cdot(p_0\alpha - (1-p_0)\beta)\right|\\\ &
= \frac{1}{\alpha + \beta} \cdot \left|1 - \alpha - \beta\right|^k \cdot \left|p_0(\alpha+\beta) - \beta\right|\\\ &
= \frac{1}{\mu + \mu\nu} \cdot \left|1 - \mu - \mu\nu\right|^k \cdot \left|p_0(\mu+\mu\nu) - \mu\nu\right|\\\ &
= \frac{1}{1 + \nu} \cdot \left|1 - \mu(1+\nu)\right|^k \cdot \left|p_0(1+\nu) - \nu\right|\\ 
\end{align*}
$$

For any deviation $\delta>0$ between $p_0$ and $\mathcal{N}$, therefore, we can calculate the earliest generation $K$ for which $|p_k - \mathcal{N}| < \delta$:

$$
\begin{align*}
 \frac{1}{1 + \nu} \cdot \left|1 - \mu(1+\nu)\right|^K \cdot \left|p_0(1+\nu) - \nu\right| & < \delta\\\
 \left|1 - \mu(1+\nu)\right|^K & < \delta \frac{1 + \nu}{\left|p_0(1+\nu) - \nu\right|}\\\
 K \cdot \log(\left|1 - \mu(1+\nu)\right|) & < \log\left(\delta \frac{1 + \nu}{\left|p_0(1+\nu) - \nu\right|}\right)\\\
 K & > \log\left(\delta \frac{1 + \nu}{\left|p_0(1+\nu) - \nu\right|} - \left|1 - \mu(1+\nu)\right|\right) 
\end{align*}
$$

Unlike the value of $\mathcal{N}$ itself, therefore, the number of generations required for $p_k$ to converge to within a given distance of $\mathcal{N}$ does depend on the mutation rate $\mu$, with higher values of $\mu$ resulting in faster convergence times.

The above calculations provide an alternative method for specifying the number of stages in an AEGIS run: rather than explicitly specifying a total number of stages, one can specify the desired value of $\delta$, and the simulation will run until all individuals in the population are at least $K$ generations removed from the starting population, then stop. In principle, this provides a more reliable method for ensuring that the population has evolved to a sufficient state of equilibrium.