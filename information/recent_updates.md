## **Core Idea**

The model is learning **LQR-style control** by observing noisy trajectories during training. The key challenge is that **you can't learn $K$ from LQR** if the state $x \rightarrow 0$, since:

$$
u = Kx \quad \Rightarrow \quad u \rightarrow 0 \text{ as } x \rightarrow 0
$$

If all states go to zero (as they do under a perfect LQR controller), the model sees nothing informative — all actions are zero. The injected noise prevents that collapse.

---

## **What the Model is Actually Learning**

### 1. **Learning LQR Gains $K$ from Data**

* By injecting **Gaussian noise** into the LQR phase of the controller, the state **never decays all the way to zero**, staying around \~0.03.
* This keeps the control signal $u = Kx$ **visible** to the model during training.
* So the model can implicitly **learn the linear relationship** between state and control from the noisy observations.

### 2. **Noise Injection as a Training Hack**

* Gaussian noise is added **after computing the next state** via dynamics:

  $$
  x_{t+1} = f(x_t, u_t), \quad \text{then} \quad y_{t+1} = x_{t+1} + \epsilon
  $$
* The model sees $y_t$, not the true $x_t$.
* This makes the trajectories **look jerky**, but they're all still stabilizing due to LQR being robust.
* These "jerky but successful" sequences become training data, showing that:

  * States don't go to 0
  * Actions are non-zero
  * Control works anyway

> **This gives the model a robust picture of "how to act" even when things look noisy.**

---

## **Training Dynamics**

* **Input to the model**:
  Cos(θ), sin(θ), θ̇, x, ẋ + actions + goal distance, etc.
* **Not training on failed trajectories** (those that don’t stabilize).
* Model sees \~19M traces, filters out \~200–300 bad ones per batch of 3000.
* **Only a quarter of the full dataset** was used in successful training runs.

---

## ⚙️ **Controller Design + Dynamics**

### Ground Truth Controller:

* Consists of:

  * Energy-based swing-up
  * LQR stabilizer
* Injects noise into LQR phase only.
* Control computed using LQR from noisy state $y_t$, **not true state** $x_t$.
* The model is not told the noise exists, i.e., it’s **treating noisy states as truth**.

### Why this helps:

* If noise weren’t added, state would decay to $10^{-8}$ → model sees no signal.
* With noise, state hovers around $10^{-2}$, so:

  $$
  u_t = Kx_t \neq 0
  $$

  → model can now infer $K$.

---

## **Model Behavior at Inference**

### “Corrective Actions”

* Despite only seeing noisy traces, the model **learns smooth control**.
* Predictions are **what the clean trajectory *would have been***.
* This indicates the model has **generalized beyond the noise**.

### Contextual Learning:

* At **Context 1** (low context length):

  * Model finds its own way to stabilize.
  * Behavior is qualitatively different from ground truth.
* At **Context 30+**:

  * Model behavior **matches the ground truth controller** very closely.
  * Shows that increasing context length improves imitation fidelity.

---

## **Evaluation Metrics (Planned and Needed)**

Two separate scores:

1. **L2 trajectory distance** during swing-up (match to ground truth)
2. **LQR cost** for stabilization (energy + control effort)

> This separation helps compare both *imitation fidelity* and *control quality*.

---

## **Future Directions**

* Extend the pipeline to other systems:

  * Acrobot (next)
  * Mountain Car (possibly too easy / deterministic)
* Possibly explore:

  * Pretraining on one system (e.g., pendulum) and fine-tuning on others.
  * Probabilistic verification / reachability analysis.
* Evaluate emergence of controller-like behavior over training checkpoints.

---

## Equations Summary

1. **Control**:

   $$
   u_t = K y_t
   $$

   (even though $y_t = x_t + \epsilon$)

2. **Dynamics**:

   $$
   x_{t+1} = f(x_t, u_t), \quad y_{t+1} = x_{t+1} + \epsilon
   $$

3. **LQR cost (for evaluation)**:

   $$
   J = \sum_t (x_t^T Q x_t + u_t^T R u_t)
   $$

4. **Swing-up energy error**:

   $$
   \tilde{E} = E_{\text{current}} - E_{\text{goal}}
   $$

---

## Key Takeaway

> **Adding Gaussian noise during training (on the LQR phase only) prevents the state from collapsing to zero.**
> This keeps the control signal informative, allowing the model to **implicitly learn the LQR gain $K$**, even though it never sees the exact equation. Over time, with enough context, the model can generalize to new systems and produce behavior that is either similar to or even better than the true controller.