## Mathematical Framework

### Stochastic Lorenz System with Noise
We simulate the **stochastic Lorenz system** with intrinsic noise modeled as Wiener processes. The equations are:

$$
\begin{aligned}
    \mathrm{d}z_1 &= 10(z_2 - z_1) \, \mathrm{d}t + \alpha \, \mathrm{d}W_1, \\
    \mathrm{d}z_2 &= [z_1(28 - z_3) - z_2] \, \mathrm{d}t + \alpha \, \mathrm{d}W_2, \\
    \mathrm{d}z_3 &= [z_1z_2 - \frac{8}{3}z_3] \, \mathrm{d}t + \alpha \, \mathrm{d}W_3.
\end{aligned}
$$

where:
- $\( z_1, z_2, z_3 \)$ are the state variables of the Lorenz system,
- $\( \alpha \)$ is the noise scaling parameter,
- $\( W_1, W_2, W_3 \)$ are independent Wiener processes.

---

### Observables with Measurement Noise

We define two observables:
1. **$\( y_1 \)$: A noisy scalar observable based on $\( z_2 \)$:**

 $$
\begin{equation}
   y_1 = z_2 + \beta \sigma_1, \quad \sigma_1 \sim \mathcal{N}(0, 1).
 \end{equation}
 $$

2. **$\( y_2 \)$: A multidimensional observable based on $\( [z_1, z_3] \)$:**

$$
\begin{equation}
   y_2 = [z_1, z_3] + \beta \sigma_2, \quad \sigma_2 \sim \mathcal{N}(0, 1).
\end{equation}
$$

Here:
- $\( \beta \)$ is the noise intensity for measurement,
- $\( \sigma_1 \)$ and $\( \sigma_2 \)$ are Gaussian noise terms.

---

### Goal of the Project

The objective is to **reconstruct $\( y_2 \)$** using only the partial scalar information from $\( y_1 \)$. This involves:

#### 1. **Delay Coordinate Embedding**  
Using Takens' embedding theorem, we reconstruct the phase space of the system from delayed coordinates of $\( y_1 \)$:

$$
\begin{equation}
\tilde{y}_1 = [y_1(t), y_1(t+\tau), \dots, y_1(t + (m-1)\tau)],
\end{equation}
$$

where:
- $\( \tau \)$ is the time delay,
- $\( m \)$ is the embedding dimension.

#### 2. **Variational Autoencoder (VAE)**  
We train a VAE to:
- Encode the embedded observable $\( \tilde{y}_1 \)$ into a low-dimensional latent space,
- Decode the latent representation to reconstruct $\( y_2 \)$.

---

### Workflow
1. Simulate the **stochastic Lorenz system** with noise.
2. Construct observables $\( y_1 \)$ and $\( y_2 \)$.
3. Apply **Delay Coordinate Embedding** to $\( y_1 \)$.
4. Train a **VAE** to approximate $\( y_2 \)$ using the embedded $\( y_1 \)$.
5. Evaluate the reconstruction performance using:
   - $\( R^2 \)$: Coefficient of determination,
   - MSE: Mean Squared Error,
   - MaxSE: Maximum Squared Error.

---

### Summary
By leveraging **delay embeddings** and **variational autoencoders**, this project explores latent dynamics of partially observed systems. The approach enables the reconstruction of the system's phase space and dynami
