# Embodied AI · 1. Learning the dynamics of a robotic finger

**Reading position — §1.3.** Section 1.2 incorporates the explanation of $F$. Continue with §1.3 to see how $F$ determines the function $f$ that we want to learn.

Suppose we know the position and velocity of a robotic finger and the torque we will apply for the next ten milliseconds. Can we predict the next position and velocity? We will first derive the prediction from mechanics. Then we will ask what we could learn from measurements alone.

## 1.1. From one second-order equation to two first-order equations

Consider a rigid finger rotating in a horizontal plane about a fixed joint. We use an unwrapped angle and ignore joint limits and contact. Assume the motor supplies torque $\tau(t)$ and viscous friction supplies the opposing torque $-b\dot\theta(t)$. The moment of inertia $J>0$ and friction coefficient $b\geq 0$ are constant.

The total torque equals the moment of inertia times the angular acceleration. Thus

```math
J\ddot\theta(t)=\tau(t)-b\dot\theta(t).
```

On a time interval $I$, define $x_1(t)=\theta(t)$, $x_2(t)=\dot\theta(t)$ and $u(t)=\tau(t)$. Differentiating the first definition gives $\dot x_1(t)=x_2(t)$. Differentiating the second gives $\dot x_2(t)=\ddot\theta(t)$, which we can now obtain from the equation of motion. Hence

```math
\begin{aligned}
\dot x_1(t)&=x_2(t),\\
\dot x_2(t)&=\frac{u(t)-b x_2(t)}{J}.
\end{aligned}
```

Why keep both coordinates? Two fingers at the same angle may be moving in opposite directions. The angle alone would give the same prediction problem two different answers, even with the same applied torque.

## 1.2. What is F?

Let $X=\mathbb R^2$ and $U=\mathbb R$. Our state trajectory and input are functions

```math
x:I\to X,\quad x(t)=\begin{pmatrix}x_1(t)\\x_2(t)\end{pmatrix},
\qquad u:I\to U.
```

Put the two derivatives into a column. We obtain

```math
\dot x(t)=
\begin{pmatrix}
x_2(t)\\[3pt]
\dfrac{u(t)-b x_2(t)}{J}
\end{pmatrix}.
```

The right side uses only the values of $x$ and $u$ at the chosen instant. We can evaluate the same expression at **any** state $\xi=(\xi_1,\xi_2)^\top$ and torque $v$, before choosing a trajectory. This defines the function

```math
\boxed{
F:X\times U\to\mathbb R^2,\qquad
F(\xi,v)=
\begin{pmatrix}
\xi_2\\[3pt]
\dfrac{v-b\xi_2}{J}
\end{pmatrix}.}
```

Substitution of $\xi=x(t)$ and $v=u(t)$ recovers exactly the column above. Therefore

```math
\boxed{\dot x(t)=F(x(t),u(t)).}
```

The same construction works for $n$ first-order equations whose right sides depend only on the current state and input. Collect their right sides into $F=(F_1,\ldots,F_n)^\top$. For fixed $v$, the map $\xi\mapsto F(\xi,v)$ is a vector field on $\mathbb R^n$ under the usual identification of tangent spaces with $\mathbb R^n$.

**Check the units.** The coordinates of $\xi$ are angle and angular velocity. Those of $F(\xi,v)$ are angular velocity and angular acceleration. Both columns have two entries, but they describe different physical quantities.

## 1.3. From an instantaneous derivative to the next state

Let $h>0$ be the time between samples. Write $t_k=kh$, $x_k=x(t_k)$ and $u_k=u(t_k)$. Assume $u(t)=u_k$ for $t_k\leq t<t_{k+1}$. The state is continuous across input changes. We solve the differential equation on each interval separately.

Fix a starting state $\xi$ and a constant torque $v$. Let $s$ denote elapsed time since the start of the interval. Denote by $z_{\xi,v}$ the solution of

```math
\dot z_{\xi,v}(s)=F(z_{\xi,v}(s),v),
\qquad z_{\xi,v}(0)=\xi.
```

For our finger this solution exists uniquely for all $s\geq 0$, as the formulas below show. We can therefore define

```math
\boxed{f_h:X\times U\to X,\qquad f_h(\xi,v)=z_{\xi,v}(h).}
```

Why does this definition apply to the sampled trajectory? The function $s\mapsto x(t_k+s)$ starts at $x_k$ and satisfies the same equation with torque $u_k$ throughout the interval. Uniqueness and continuity at the endpoint give

```math
x_{k+1}=f_h(x_k,u_k).
```

The subscript records the sampling interval. Once $h$ is fixed, we write $f=f_h$.

### Computing the solution

For readability write $z=z_{\xi,v}$. The second equation involves only $z_2$ and the constant $v$. For $b>0$, set $\lambda=b/J$. Multiplying by $e^{\lambda s}$ gives

```math
\frac{d}{ds}\left(e^{\lambda s}z_2(s)\right)
=\frac{v}{J}e^{\lambda s}.
```

Integrate from $0$ to $s$ and use $z_2(0)=\xi_2$.

```math
e^{\lambda s}z_2(s)-\xi_2
=\frac{v}{b}(e^{\lambda s}-1).
```

Thus

```math
z_2(s)=e^{-\lambda s}\xi_2+\frac{v}{b}(1-e^{-\lambda s}).
```

Since $\dot z_1=z_2$, a second integration gives

```math
\begin{aligned}
z_1(s)&=\xi_1+\int_0^s z_2(r)\,dr\\
&=\xi_1+\frac{1-e^{-\lambda s}}{\lambda}\xi_2
+\frac{v}{b}\left(s-\frac{1-e^{-\lambda s}}{\lambda}\right).
\end{aligned}
```

Set $q=e^{-\lambda h}$ and $c=(1-q)/\lambda$. Evaluating both coordinates at $s=h$ and collecting coefficients yields

```math
f_h(\xi,v)=
\underbrace{\begin{pmatrix}1&c\\0&q\end{pmatrix}}_{A_h}\xi
+
\underbrace{\begin{pmatrix}(h-c)/b\\(1-q)/b\end{pmatrix}}_{B_h}v.
```

For $b=0$ we integrate $\dot z_2=v/J$ directly. This gives

```math
f_h(\xi,v)=
\begin{pmatrix}
\xi_1+h\xi_2+\dfrac{h^2v}{2J}\\[4pt]
\xi_2+\dfrac{hv}{J}
\end{pmatrix}.
```

**A finger starting from rest.** Take $\xi=(0,0)^\top$, $b=0$, $J=0.005\ \mathrm{kg\cdot m^2}$, $v=0.1\ \mathrm{N\cdot m}$ and $h=0.01\ \mathrm{s}$. Then

```math
F(\xi,v)=\begin{pmatrix}0\\20\end{pmatrix},
\qquad
f_h(\xi,v)=\begin{pmatrix}0.001\\0.2\end{pmatrix}.
```

The initial angular velocity is zero. During the interval it grows to $0.2$ rad/s. Its average is $0.1$ rad/s, so the finger moves through $0.001$ rad. This explains why the approximation $\xi+hF(\xi,v)$ misses the angular displacement in this example.

## 1.4. What can we learn from measurements?

Suppose we can measure both state coordinates and know the applied torque, but have no values for $J$ or $b$. With a fixed sampling interval, we record $N$ transitions

```math
\mathcal D=\big((x_k,u_k,x_{k+1})\big)_{k=0}^{N-1}.
```

For example, the frictionless calculation above gives one training pair. The input is $((0,0)^\top,0.1)$ and the target is $(0.001,0.2)^\top$. We would like to predict the next state for previously unseen combinations of state and torque. This is **generalization**.

Why is agreement with the observations insufficient? Consider a scalar function $g$ with $g(0)=0$, $g(1)=1$ and $g(2)=4$. Every polynomial

```math
g_a(r)=r^2+a\,r(r-1)(r-2),\qquad a\in\mathbb R,
```

fits the observations, yet $g_a(3)=9+6a$ can take any real value. Even analyticity leaves this ambiguity. The assumptions that guide our choice among possible predictions are called **inductive bias**.

## 1.5. Choosing a family of functions and a loss

For the finger, §1.3 gives us a reason to consider the hypothesis space

```math
\mathcal H=\{f_{A,B}:(\xi,v)\mapsto A\xi+Bv
\mid A\in\mathbb R^{2\times2},\ B\in\mathbb R^{2\times1}\}.
```

We allow all six entries to vary independently. This gives the learner more freedom than the mechanical model, where two physical parameters determine all six entries for fixed $h$.

Write $w=(A,B)$ and $f_w=f_{A,B}$. To compare errors in angle and angular velocity, choose positive reference scales $s_\theta$ and $s_\omega$ with the corresponding units. Define the loss

```math
\ell(\widehat\xi,\xi)=
\left(\frac{\widehat\xi_1-\xi_1}{s_\theta}\right)^2+
\left(\frac{\widehat\xi_2-\xi_2}{s_\omega}\right)^2.
```

Both summands are dimensionless. Averaging over the measured transitions gives the **empirical risk**

```math
L_{\mathcal D}(w)=\frac1N\sum_{k=0}^{N-1}
\ell(f_w(x_k,u_k),x_{k+1}).
```

Learning by empirical risk minimization means choosing

```math
w^\ast\in\arg\min_{w} L_{\mathcal D}(w),
\qquad \widehat f=f_{w^\ast}.
```

A minimizer need not be unique. For instance, if every recorded torque is zero, $A x_k+B u_k=A x_k$ for every $B$. Even a million such observations would tell us nothing about $B$ within this hypothesis space.

## 1.6. Which function is the robot learning?

Imagine the finger is part of a hand reaching for a glass. Let $y_k$ denote a sensor reading. Each question below specifies a different mathematical task.

| Question | Function |
|---|---|
| Where will the finger be after one more sample? | Dynamics $x_{k+1}=f_h(x_k,u_k)$ |
| What would the sensor read in this state? | Observation model $y_k=H(x_k)$ |
| Given sensor readings and past inputs, what is the current state? | State estimator $\widehat x_k=g(y_{0:k},u_{0:k-1})$ |
| Given the state, what torque should we apply? | Policy $u_k=\pi(x_k)$ |
| Starting here, what cumulative reward do we expect under this policy? | Value function $V^\pi(x_k)$ |

Here $y_{0:k}$ means the sequence from $y_0$ through $y_k$, and similarly for the inputs. Our first learning problem concerns the dynamics alone.

**Next question.** What condition on the measured triples $(x_{1,k},x_{2,k},u_k)$ makes the least-squares estimate of all six entries unique? Here $x_{i,k}=x_i(t_k)$.
