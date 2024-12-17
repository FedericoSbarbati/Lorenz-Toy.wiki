## **Network Framework**

### **Encoder and Decoder Training Workflow**

The workflow is structured into two main stages:

---

#### **1. Training the Encoder**

The first step focuses on training an **encoder** to extract the essential features of $y_1$ by reconstructing it using a dummy decoder. The goal is to capture the most relevant latent dynamics of $y_1$, providing a **latent representation** that encodes meaningful information about the system.

- Given the noisy observable $y_1$, the **encoder** maps $y_1$ to a latent space $z$ of reduced dimensionality:

$$
\begin{equation}
  z = \text{Encoder}(\tilde{y}_1),
\end{equation}
$$

  where $\tilde{y}_1 = [y_1(t), y_1(t+\tau), \dots, y_1(t + (m-1)\tau)]$ is the **Delay Coordinate Embedding** of $y_1$.

- The **dummy decoder** reconstructs $\tilde{y}_1$ from $z$ to ensure the latent space preserves the essential features of $y_1$:

$$
\begin{equation}
  \hat{y}_1 = \text{Decoder}(z),
\end{equation}
$$

  where $\hat{y}_1$ is the reconstructed observable.

By minimizing the reconstruction error (e.g., MSE), the encoder learns a robust latent representation of $y_1$, which approximates the **global phase space** of the system.

---

#### **2. Training the Specialized Decoder**

Once the encoder is trained, the next step is to **freeze the encoder parameters** and train a specialized decoder to reconstruct $y_2$. The frozen encoder ensures that the latent space remains fixed and continues to represent the essential dynamics extracted from $y_1$.

- The **decoder** takes the latent representation $z$ from the pre-trained encoder and learns to reconstruct $y_2$:

$$
\begin{equation}
  \hat{y}_2 = \text{Decoder}(z).
\end{equation}
$$

- During this phase:
  - The gradients of the encoder are frozen to avoid altering its learned latent representation.
  - The decoder is optimized to specialize in the reconstruction of $y_2$.

---

### **Summary of the Approach**

1. **Encoder Stage**: Train the encoder with a dummy decoder to reconstruct $y_1$, ensuring the latent space captures essential features of the system dynamics.

2. **Decoder Stage**: Freeze the encoder and train a specialized decoder to reconstruct $y_2$, leveraging the learned latent space as a **global representation** of the system.

This two-stage approach ensures that the decoder benefits from a latent representation $z$ that is already optimized to describe the dynamics encoded in $y_1$, enabling a more accurate reconstruction of $y_2$.

---

### **Equations Overview**

- **Latent space mapping**:

$$
\begin{equation}
  z = \text{Encoder}(\tilde{y}_1).
\end{equation}
$$

- **Reconstruction of $y_1$ during encoder training**:

$$
\begin{equation}
  \hat{y}_1 = \text{Decoder}(z).
\end{equation}
$$

- **Reconstruction of $y_2$ using the specialized decoder**:

$$
\begin{equation}
  \hat{y}_2 = \text{Decoder}(z).
\end{equation}
$$

---

### **Key Benefits**

- **Modularity**: The encoder and decoder are trained separately, allowing for flexibility in architecture and optimization.
- **Feature Extraction**: The encoder learns a meaningful latent representation of $y_1$ that generalizes to the reconstruction of $y_2$.
- **Efficiency**: By freezing the encoder, computational resources are focused on fine-tuning the decoder.

This strategy effectively decouples the feature extraction (encoder) and target reconstruction (decoder), providing a robust framework for analyzing the latent dynamics of the system.

