# Worked Example — Formulas Used in the MECH / STR Overlay Project

**Simple English guide with every calculation shown**

This document walks through **one small example from start to finish**.  
It uses easy numbers so you can check every step by hand.  
The **same formulas** are what the real project uses on large CAD drawings (like TP-104).

---

## What the project is trying to do (big picture)

1. The **mechanical drawing (MECH)** and the **structural drawing (STR)** show the same building, but they are often drawn in different places, sizes, or rotations.
2. The project finds matching **grid corners** (for example A/1, B/1, …).
3. It computes a **similarity transform** (scale + rotation + shift) that moves STR points into MECH space.
4. It checks that the fit is good (residuals, RANSAC, leave-one-out).
5. After the drawings line up, it measures **mismatches** in millimetres (offsets, clashes, bolts, …).

Think of it like placing a clear plastic structural plan on top of a mechanical plan so the grid lines match, then looking for parts that still do not agree.

---

## Our toy building (the example data)

Imagine a tiny 1 × 1 square grid in the **STR** drawing:

| Grid corner label | STR coordinates \((x_s,\ y_s)\) |
|---|---|
| A/1 | (0, 0) |
| B/1 | (1, 0) |
| B/2 | (1, 1) |
| A/2 | (0, 1) |

In the **MECH** drawing, the same corners exist, but the whole grid was:

- **scaled** by \(s = 2\) (everything twice as big),
- **rotated** by \(\theta = 90^\circ\) counter-clockwise,
- **shifted** by \(t_x = 10\), \(t_y = 5\).

So the true MECH positions are:

| Label | MECH coordinates \((x_m,\ y_m)\) |
|---|---|
| A/1 | (10, 5) |
| B/1 | (10, 7) |
| B/2 | (8, 7) |
| A/2 | (8, 5) |

**How those MECH numbers were made (one point shown in detail later):**  
STR point → scale → rotate → then add the shift.

We will now pretend we **do not know** \(s\), \(\theta\), and \(t\), and we will **recover** them from the paired corners — exactly like the project.

Also assume:

- Median MECH grid spacing = **3000 mm** (used later for RANSAC / LOO limits).  
  (In the toy square the spacing is 2 MECH units after scale; for threshold formulas we use a realistic plant spacing of 3000 mm, as on a real job.)

---

# Part A — Alignment formulas

## Step 1 — Similarity transform (the mapping formula)

### What it means
A **similarity** means: same shape, only bigger/smaller, turned, and moved.  
No stretching in one direction only (no shear).

### Formula

\[
\begin{bmatrix} x' \\ y' \end{bmatrix}
=
s
\begin{bmatrix}
\cos\theta & -\sin\theta \\
\sin\theta & \cos\theta
\end{bmatrix}
\begin{bmatrix} x_s \\ y_s \end{bmatrix}
+
\begin{bmatrix} t_x \\ t_y \end{bmatrix}
\]

In words:

> Take a STR point \((x_s, y_s)\).  
> Multiply by scale \(s\).  
> Rotate by angle \(\theta\).  
> Add translation \((t_x, t_y)\).  
> You get the point in MECH coordinates \((x', y')\).

Equivalently (what the code stores):

\[
x' = a\,x_s + b\,y_s + t_x
\]
\[
y' = c\,x_s + d\,y_s + t_y
\]

where

\[
a = s\cos\theta,\quad
b = -s\sin\theta,\quad
c = s\sin\theta,\quad
d = s\cos\theta.
\]

### Fully worked calculation for one point

Take STR point **B/1** = \((1,\ 0)\).  
Known truth: \(s=2\), \(\theta=90^\circ\), \(t=(10,\ 5)\).

\[
\cos 90^\circ = 0,\qquad \sin 90^\circ = 1
\]

**First multiply by the rotation matrix, then by scale:**

\[
\begin{bmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{bmatrix}
\begin{bmatrix} 1 \\ 0 \end{bmatrix}
=
\begin{bmatrix} 0\cdot 1 + (-1)\cdot 0 \\ 1\cdot 1 + 0\cdot 0 \end{bmatrix}
=
\begin{bmatrix} 0 \\ 1 \end{bmatrix}
\]

\[
s \times \begin{bmatrix} 0 \\ 1 \end{bmatrix}
=
2 \times \begin{bmatrix} 0 \\ 1 \end{bmatrix}
=
\begin{bmatrix} 0 \\ 2 \end{bmatrix}
\]

**Add the shift:**

\[
\begin{bmatrix} 0 \\ 2 \end{bmatrix}
+
\begin{bmatrix} 10 \\ 5 \end{bmatrix}
=
\begin{bmatrix} 10 \\ 7 \end{bmatrix}
\]

So STR \((1, 0)\) maps to MECH \((10, 7)\). That matches our table.

**Using \(a,b,c,d\):**

\[
a = 2\cdot 0 = 0,\quad
b = -2\cdot 1 = -2,\quad
c = 2\cdot 1 = 2,\quad
d = 2\cdot 0 = 0
\]

\[
x' = 0\cdot 1 + (-2)\cdot 0 + 10 = 10
\]
\[
y' = 2\cdot 1 + 0\cdot 0 + 5 = 7
\]

Same answer.

---

## Step 2 — Pair the corners (correspondences)

The project pairs the same labels:

| \(i\) | Label | STR \(p_i\) | MECH \(q_i\) |
|---|---|---|---|
| 1 | A/1 | (0, 0) | (10, 5) |
| 2 | B/1 | (1, 0) | (10, 7) |
| 3 | B/2 | (1, 1) | (8, 7) |
| 4 | A/2 | (0, 1) | (8, 5) |

These four pairs are the **input** to the Umeyama fit.

---

## Step 3 — Umeyama closed-form fit (recover \(s\), \(R\), \(t\))

### What it means
Umeyama finds the **best** scale, rotation, and shift so that when every STR point is transformed, it lands as close as possible to its MECH partner (least squares).

### Steps the algorithm follows

### 3.1 Compute the centres (averages)

STR centre:

\[
\mu_p
=
\frac{1}{4}\Big[
(0,0)+(1,0)+(1,1)+(0,1)
\Big]
=
\frac{(0+1+1+0,\ 0+0+1+1)}{4}
=
\frac{(2,\ 2)}{4}
=
(0.5,\ 0.5)
\]

MECH centre:

\[
\mu_q
=
\frac{1}{4}\Big[
(10,5)+(10,7)+(8,7)+(8,5)
\Big]
=
\frac{(36,\ 24)}{4}
=
(9,\ 6)
\]

**Meaning:** \(\mu_p\) is the “middle” of the STR cloud; \(\mu_q\) is the middle of the MECH cloud.

### 3.2 Centre the points (subtract the averages)

| Point | STR centred \(p_i - \mu_p\) | MECH centred \(q_i - \mu_q\) |
|---|---|---|
| A/1 | (0−0.5, 0−0.5) = (−0.5, −0.5) | (10−9, 5−6) = (1, −1) |
| B/1 | (1−0.5, 0−0.5) = (0.5, −0.5) | (10−9, 7−6) = (1, 1) |
| B/2 | (1−0.5, 1−0.5) = (0.5, 0.5) | (8−9, 7−6) = (−1, 1) |
| A/2 | (0−0.5, 1−0.5) = (−0.5, 0.5) | (8−9, 5−6) = (−1, −1) |

**Meaning:** We temporarily move both clouds so their centres sit at the origin. That makes it easier to find only rotation and scale first.

### 3.3 Rotation and scale (idea, then result)

The algorithm builds a **covariance** between the centred STR and MECH clouds, then uses **SVD** (a standard matrix method) to get the best rotation matrix \(R\).

For this clean example, the best rotation is **90° counter-clockwise**:

\[
R
=
\begin{bmatrix}
0 & -1 \\
1 & 0
\end{bmatrix}
\]

**Check one centred point by hand:**

Take centred STR (−0.5, −0.5):

\[
R\begin{bmatrix}-0.5\\-0.5\end{bmatrix}
=
\begin{bmatrix}
0\cdot(-0.5)+(-1)\cdot(-0.5)\\
1\cdot(-0.5)+0\cdot(-0.5)
\end{bmatrix}
=
\begin{bmatrix}0.5\\-0.5\end{bmatrix}
\]

After scale \(s=2\):

\[
2\begin{bmatrix}0.5\\-0.5\end{bmatrix}
=
\begin{bmatrix}1\\-1\end{bmatrix}
\]

That equals the centred MECH point for A/1. Good.

**Scale formula (Umeyama idea):**

\[
s
=
\frac{\text{(how much the rotated STR directions match MECH)}}{\text{(STR variance)}}
\]

In this example it evaluates to:

\[
s = 2
\]

### 3.4 Translation

\[
t = \mu_q - s\,R\,\mu_p
\]

Compute \(R\mu_p\):

\[
R\begin{bmatrix}0.5\\0.5\end{bmatrix}
=
\begin{bmatrix}
0\cdot 0.5 + (-1)\cdot 0.5 \\
1\cdot 0.5 + 0\cdot 0.5
\end{bmatrix}
=
\begin{bmatrix}-0.5\\0.5\end{bmatrix}
\]

\[
s\,R\,\mu_p
=
2\begin{bmatrix}-0.5\\0.5\end{bmatrix}
=
\begin{bmatrix}-1\\1\end{bmatrix}
\]

\[
t
=
\begin{bmatrix}9\\6\end{bmatrix}
-
\begin{bmatrix}-1\\1\end{bmatrix}
=
\begin{bmatrix}10\\5\end{bmatrix}
\]

So:

\[
t_x = 10,\qquad t_y = 5
\]

### 3.5 Final recovered transform

\[
s = 2,\quad \theta = 90^\circ,\quad t = (10,\ 5)
\]

\[
a=0,\quad b=-2,\quad c=2,\quad d=0,\quad t_x=10,\quad t_y=5
\]

**This is what the project would write into `transform.json` for this toy case.**

---

## Step 4 — Apply the transform to every STR point

For each STR point, compute \((x', y')\) and compare to the true MECH point.

### Point A/1: STR (0, 0)

\[
x' = 0\cdot 0 + (-2)\cdot 0 + 10 = 10
\]
\[
y' = 2\cdot 0 + 0\cdot 0 + 5 = 5
\]
True MECH = (10, 5) → perfect match.

### Point B/1: STR (1, 0)

\[
x' = 0\cdot 1 + (-2)\cdot 0 + 10 = 10
\]
\[
y' = 2\cdot 1 + 0\cdot 0 + 5 = 7
\]
True MECH = (10, 7) → perfect match.

### Point B/2: STR (1, 1)

\[
x' = 0\cdot 1 + (-2)\cdot 1 + 10 = 8
\]
\[
y' = 2\cdot 1 + 0\cdot 1 + 5 = 7
\]
True MECH = (8, 7) → perfect match.

### Point A/2: STR (0, 1)

\[
x' = 0\cdot 0 + (-2)\cdot 1 + 10 = 8
\]
\[
y' = 2\cdot 0 + 0\cdot 1 + 5 = 5
\]
True MECH = (8, 5) → perfect match.

---

## Step 5 — Residuals and RMS (how good is the fit?)

### Formula

For each pair \(i\):

\[
r_i
=
\sqrt{(x'_i - x_{m,i})^2 + (y'_i - y_{m,i})^2}
\]

\[
\text{RMS}
=
\sqrt{\frac{1}{n}\sum_{i=1}^{n} r_i^2}
\]

### In our perfect example

\[
r_1=r_2=r_3=r_4=0
\]

\[
\text{RMS}=\sqrt{0}=0
\]

**Meaning:** After mapping, every STR corner lands exactly on its MECH corner.

### Extra: what if one point is noisy?

Suppose MECH A/1 was recorded as (13, 5) instead of (10, 5) — 3 units wrong in \(x\).

Then for A/1:

\[
r_1=\sqrt{(10-13)^2+(5-5)^2}=\sqrt{9}=3
\]

If the other three residuals stay 0:

\[
\text{RMS}
=
\sqrt{\frac{0+0+0+9}{4}}
=
\sqrt{2.25}
=
1.5
\]

**Meaning:** RMS is the “typical” leftover error size after alignment.

---

## Step 6 — RANSAC inlier radius (ignore bad pairs)

### Formula used in the project

\[
\tau = 0.002 \times (\text{median MECH grid spacing})
\]

### Calculation (plant-scale spacing)

Median MECH spacing = 3000 mm:

\[
\tau = 0.002 \times 3000 = 6\ \text{mm}
\]

### What happens

- If a corner’s residual \(r_i \le 6\) mm → count it as an **inlier** (trusted pair).
- If \(r_i > 6\) mm → treat it as an **outlier** (maybe a wrong label).

The project tries many small hypotheses (from pairs of correspondences), keeps the one with the **most inliers** (and best RMS), then **refits Umeyama** on those inliers.

### In our perfect example

All four residuals are 0, and \(0 \le 6\), so **all 4 / 4 are inliers**.

---

## Step 7 — Leave-one-out stability check

### Formula

\[
r_{\text{LOO}}
\le
0.005 \times (\text{median MECH grid spacing})
\]

### Calculation

\[
0.005 \times 3000 = 15\ \text{mm}
\]

### What happens

1. Remove one inlier.
2. Refit the transform using the remaining points.
3. Transform the removed point and measure its residual \(r_{\text{LOO}}\).
4. Require \(r_{\text{LOO}} \le 15\) mm.
5. Repeat for every inlier.

**Meaning:** The fit must not depend on a single “lucky” bad point.

### In our perfect example

Any 3 points already determine the same similarity, so each left-out point still lands exactly → \(r_{\text{LOO}}=0\le 15\). **Pass.**

---

## Step 8 — Units / scale sanity check

### Formulas

\[
s_{\text{expected}}
=
\text{MECH units per one STR unit (from drawing units / user choice)}
\]

\[
s_{\text{grid}}
=
\frac{\text{median MECH grid spacing}}{\text{median STR grid spacing}}
\]

Gate:

\[
\left|\frac{s}{s_{\text{expected}}} - 1\right| \le 0.02
\]

(That means the fitted scale may differ from the expected scale by at most about **2%**.)

### Example

Suppose both drawings are in millimetres, so:

\[
s_{\text{expected}} = 1
\]

Our fitted scale is \(s=2\) in the **toy** geometry (because we deliberately doubled the MECH square).  
Then:

\[
\left|\frac{2}{1}-1\right|=1 > 0.02
\]

→ This would **fail** the units gate (as it should: the drawings are not the same physical scale).

On a real TP-104 job, both grids are the same size, so typically:

\[
s \approx 1.000,\qquad
\left|\frac{1.000}{1}-1\right|=0 \le 0.02
\]

→ **Pass.**

---

# Part B — After alignment: mismatch calculations

Once STR geometry is mapped into MECH space, the project measures disagreements **in millimetres**.

Below are three checks with full arithmetic.

---

## Step 9 — Edge offset check

### Idea
A MECH edge and a STR edge are supposed to line up.  
Measure the gap between them.  
If the gap is small enough, ignore it. If larger, flag an **OFFSET**.

### Typical TP-104 numbers

- Search distance: 25 mm (only compare edges that are at most 25 mm apart)
- Tolerance: 5 mm (your UI “Ignore offsets up to ___ mm”)
- Minimum overlap along the edges: 300 mm

### Decision rule

\[
\text{if } d \le \text{tolerance} \Rightarrow \text{OK (do not report)}
\]
\[
\text{if } d > \text{tolerance} \Rightarrow \text{report OFFSET}
\]

### Example A — within tolerance

Measured gap:

\[
d = 3.0\ \text{mm}
\]

Tolerance = 5 mm:

\[
3.0 \le 5 \Rightarrow \textbf{ignore (not an error)}
\]

### Example B — above tolerance

Measured gap:

\[
d = 9.9\ \text{mm}
\]

\[
9.9 > 5 \Rightarrow \textbf{flag OFFSET 9.9 mm}
\]

(This is the same idea as findings like `MM-0048 OFFSET 9.9mm`.)

### If the user sets tolerance to 3 mm

Same gap 9.9 mm:

\[
9.9 > 3 \Rightarrow \text{still flagged}
\]

A gap of 2.5 mm:

\[
2.5 \le 3 \Rightarrow \text{ignored}
\]

---

## Step 10 — Clash / opening check

### Idea
Nothing structural should pass through a MECH opening (for example a chute).  
If a STR member overlaps the opening, report how long that overlap is.

### Example (TP-104 style)

Overlap length through chute opening:

\[
L = 1389\ \text{mm}
\]

Report:

\[
\textbf{CLASH } 1389\ \text{mm}
\]

(e.g. finding `MM-0024`).

There is no “ignore if under 5 mm” from the offset slider here — clash length is a different check with its own rules.

---

## Step 11 — Bolt ↔ hole distance

### Idea
A bolt centre should sit in / near a hole centre.

Distance between centres:

\[
d
=
\sqrt{(x_b - x_h)^2 + (y_b - y_h)^2}
\]

### Example

Bolt at \((100.0,\ 200.0)\), hole at \((101.2,\ 200.0)\):

\[
d
=
\sqrt{(100.0-101.2)^2 + (200.0-200.0)^2}
=
\sqrt{(-1.2)^2}
=
1.2\ \text{mm}
\]

If the bolt check’s tolerance is 1.0 mm:

\[
1.2 > 1.0 \Rightarrow \textbf{flag}
\]

If tolerance is 2.0 mm:

\[
1.2 \le 2.0 \Rightarrow \textbf{OK}
\]

---

# Part C — One-page “story” of the full example

1. **Start with paired corners** A/1, B/1, B/2, A/2 in STR and MECH.  
2. **Umeyama** finds \(s=2\), \(\theta=90^\circ\), \(t=(10,5)\).  
3. **Map every STR point** with \(x'=ax_s+by_s+t_x\), \(y'=cx_s+dy_s+t_y\).  
4. **Residuals** are all 0 → **RMS = 0**.  
5. **RANSAC** uses \(\tau=6\) mm (for 3000 mm spacing); all points are inliers.  
6. **Leave-one-out** limit is 15 mm; all pass.  
7. **Units gate** checks that fitted scale matches expected units (within 2%).  
8. **After alignment**, measure millimetre problems:
   - offset 3 mm with tol 5 → ignore  
   - offset 9.9 mm with tol 5 → flag  
   - clash length 1389 mm → flag  
   - bolt–hole distance 1.2 mm → flag or pass depending on bolt tolerance  

That is the full pipeline in miniature.

---

# Quick formula sheet

| Step | Formula |
|---|---|
| Similarity | \(x'=s(x_s\cos\theta - y_s\sin\theta)+t_x\), \(y'=s(x_s\sin\theta + y_s\cos\theta)+t_y\) |
| Matrix form | \(x'=ax_s+by_s+t_x\), \(y'=cx_s+dy_s+t_y\) |
| Centres | \(\mu = \frac{1}{n}\sum \text{points}\) |
| Translation | \(t=\mu_q - s R \mu_p\) |
| Residual | \(r_i=\sqrt{(x'_i-x_{m,i})^2+(y'_i-y_{m,i})^2}\) |
| RMS | \(\sqrt{\text{mean}(r_i^2)}\) |
| RANSAC radius | \(\tau=0.002\times\text{median MECH spacing}\) |
| LOO limit | \(0.005\times\text{median MECH spacing}\) |
| Scale gate | \(\|s/s_{\text{expected}}-1\|\le 0.02\) |
| Offset decision | report if distance \(>\) tolerance |
| Bolt distance | \(d=\sqrt{(x_b-x_h)^2+(y_b-y_h)^2}\) |

---

# Notes for reports / viva

- These are **geometric / mathematical formulas**, not a trained neural network.  
- On a real TP-104 job the fitted scale is usually \(s\approx 1\) and rotation \(\approx 0^\circ\); most of the work is finding the correct **translation** and then measuring millimetre mismatches.  
- The toy example uses \(s=2\) and \(90^\circ\) on purpose so every multiply/add is easy to see by hand.

---

*Document location:*  
`E:\VIT\CSE(IOT, CS & BT)\Third year\Sem5\VIT-GrpProject\EDI\New folder\Example\Worked_Example_Formulas.md`
