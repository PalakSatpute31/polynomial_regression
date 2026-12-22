<img width="1042" height="745" alt="Choosing-Between-Nonlinear-and-Polynomial-Regression--A-Technical-Guide" src="https://github.com/user-attachments/assets/ab6f92b4-f532-4fc4-a07d-184a1b0326a7" />
# polynomial_regression

![Uploading Choosing-Between-Nonlinear-and-Polynomial-Regression--A-Technical-Guide.webp…]()




[polynomial_reference_readme.md](https://github.com/user-attachments/files/36719164/polynomial_reference_readme.md)
# Polynomials: Formal Reference & Analysis

![Math](https://img.shields.io/badge/Topic-Algebra_%26_Analysis-blue)
![Status](https://img.shields.io/badge/Status-Reference-success)
![Notation](https://img.shields.io/badge/Notation-LaTeX-informational)

A concise, formal reference covering the structural definitions, classification, analytical properties, and graphical behavior of single-variable polynomials over real ($\mathbb{R}$) and complex ($\mathbb{C}$) fields.

---

## 1. Formal Definition

A **polynomial** is a formal algebraic expression constructed from an indeterminate (variable) $x$ and a finite sequence of coefficients $a_0, a_1, \dots, a_n$ drawn from a field (typically $\mathbb{R}$ or $\mathbb{C}$), combined exclusively through addition, subtraction, multiplication, and non-negative integer exponentiation:

$$P(x) = \sum_{i=0}^{n} a_i x^i = a_n x^n + a_{n-1} x^{n-1} + \dots + a_1 x + a_0$$

> **Note:** Expressions containing negative or non-integer exponents ($x^{-2}, x^{1/2}$), variables in denominators ($\frac{1}{x}$), or transcendental operations ($\sin x, e^x, \ln x$) do not belong to the polynomial ring $\mathbb{R}[x]$.

---

## 2. Core Structural Definitions

- **Degree ($\deg P$):** The largest exponent $n$ such that the corresponding coefficient $a_n \neq 0$. The zero polynomial ($P(x) = 0$) is conventionally assigned a degree of $-\infty$ or left undefined.
- **Leading Coefficient ($a_n$):** The coefficient of the highest-degree term. When $a_n = 1$, the polynomial is classified as **monic**.
- **Constant Term ($a_0$):** The term of degree zero, representing the vertical intercept $P(0)$.
- **Roots (Zeros):** Values $r$ satisfying $P(r) = 0$. The multiplicity of a root $r$ is the highest integer $k$ such that $(x - r)^k$ divides $P(x)$.

---

## 3. Classification by Degree

| Classification | Degree | Standard Form | Representative Example | Maximum Real Roots |
| :--- | :---: | :--- | :--- | :---: |
| **Constant** | $0$ | $a_0 \quad (a_0 \neq 0)$ | $7$ | $0$ |
| **Linear** | $1$ | $a_1 x + a_0$ | $3x - 5$ | $1$ |
| **Quadratic** | $2$ | $a_2 x^2 + a_1 x + a_0$ | $x^2 - 4x + 3$ | $2$ |
| **Cubic** | $3$ | $a_3 x^3 + a_2 x^2 + a_1 x + a_0$ | $x^3 - 3x^2 - x + 3$ | $3$ |
| **Quartic** | $4$ | $a_4 x^4 + \dots + a_0$ | $x^4 - 5x^2 + 4$ | $4$ |

---

## 4. Analytical Properties & Key Theorems

- **Continuity & Smoothness:** Every polynomial function $P: \mathbb{R} \to \mathbb{R}$ is infinitely differentiable ($C^\infty$) across its entire domain. A polynomial of degree $n$ possesses at most $n - 1$ local extrema (turning points) and at most $n - 2$ inflection points.
- **Polynomial Remainder Theorem:** For any real or complex number $r$, the remainder of the Euclidean division of $P(x)$ by $(x - r)$ is strictly equal to $P(r)$.
- **Factor Theorem:** $(x - r)$ is a factor of $P(x)$ if and only if $P(r) = 0$.
- **Fundamental Theorem of Algebra:** Every non-constant single-variable polynomial of degree $n$ with complex coefficients has exactly $n$ roots in $\mathbb{C}$, counted with multiplicity.

---

## 5. Reference Example: Cubic Polynomial

Consider the monic cubic polynomial:

$$P(x) = x^3 - 3x^2 - x + 3$$

### Evaluation Table

| $x$ | $-2$ | $-1$ | $0$ | $1$ | $2$ | $3$ | $4$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **$P(x)$** | $-15$ | $0$ | $3$ | $0$ | $-3$ | $0$ | $21$ |

- **End Behavior:** Opposite end behavior as $x \to \pm\infty$ (characteristic of odd-degree polynomials).
- **Local Extrema:** $n - 1 = 2$ turning points.
- **Real Roots:** $r \in \{-1, 1, 3\}$.

---

## 6. Usage & Contributing

This document uses standard GitHub Flavored Markdown (GFM) with LaTeX math rendering. Feel free to fork, submit issues, or open a pull request to expand sections such as numerical root-finding algorithms or multivariate polynomials.

