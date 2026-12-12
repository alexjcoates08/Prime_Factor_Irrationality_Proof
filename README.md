# Prime_Factor_Irrationality_Proof

# Proof of the Irrationality of $\sqrt{2}$ via Prime Factorisation

## Overview
This repository presents a proof that $\sqrt{2}$ is irrational using the **Fundamental Theorem of Arithmetic** (the unique prime factorisation of integers greater than $1$). 

Rather than relying on standard parity arguments (checking whether numbers are even or odd), this approach examines the total count of prime factors—counted with multiplicity—on both sides of an algebraic identity.

---

## Theorem
$\sqrt{2}$ is irrational; that is, there do not exist integers $a, b \in \mathbb{Z}$ with $b \neq 0$ such that:

$$\sqrt{2} = \frac{a}{b}$$

---

## Lemma (Parity of Prime Factors in Perfect Squares)
Every perfect square $n^2$ (where $n \in \mathbb{Z}^+$) has an **even** total number of prime factors, counted with multiplicity.

### Proof of Lemma
By the Fundamental Theorem of Arithmetic, any integer $n > 1$ can be written uniquely as a product of primes:

$$n = p_1^{\alpha_1} p_2^{\alpha_2} \cdots p_k^{\alpha_k}$$

The total number of prime factors of $n$ (with multiplicity) is the sum of its exponents:

$$\Omega(n) = \sum_{i=1}^{k} \alpha_i$$

Squaring $n$ doubles every exponent in its prime factorisation:

$$n^2 = p_1^{2\alpha_1} p_2^{2\alpha_2} \cdots p_k^{2\alpha_k}$$

Thus, the total number of prime factors of $n^2$ is:

$$\Omega(n^2) = \sum_{i=1}^{k} 2\alpha_i = 2\sum_{i=1}^{k} \alpha_i = 2\Omega(n)$$

Since $2\Omega(n)$ is divisible by $2$, every perfect square has an **even** number of prime factors. (Note: For $n = 1$, $\Omega(1^2) = 0$, which is also even.) $\blacksquare$

---

## Proof of Main Theorem
Suppose, for the sake of contradiction, that $\sqrt{2}$ is rational. Then there exist positive integers $a, b \in \mathbb{Z}^+$ such that:

$$\sqrt{2} = \frac{a}{b}$$

Squaring both sides and multiplying by $b^2$ gives:

$$2b^2 = a^2$$

Now, compare the total number of prime factors (counted with multiplicity) on both sides of the equation:

1. **Right-hand side ($a^2$):** Since $a^2$ is a perfect square, by our Lemma it has an **even** number of prime factors:
   $$\Omega(a^2) = 2\Omega(a)$$

2. **Left-hand side ($2b^2$):** Since $b^2$ is a perfect square, it has an even number of prime factors. Multiplying $b^2$ by the prime number $2$ adds exactly one additional prime factor:
   $$\Omega(2b^2) = \Omega(b^2) + 1 = 2\Omega(b) + 1$$

This implies that $2b^2$ has an **odd** number of prime factors, whereas $a^2$ has an **even** number of prime factors. 

By the **Fundamental Theorem of Arithmetic**, the prime factorisation of any integer is unique, so it is impossible for the same integer to have both an even and an odd number of prime factors. This is a contradiction.

Therefore, our initial assumption is false, and $\sqrt{2}$ is irrational. $\blacksquare$

---

## Generalisation
Notice that this exact argument immediately generalises to prove that **$\sqrt{p}$ is irrational for any prime $p$**, since $\Omega(pb^2) = 2\Omega(b) + 1$ remains odd for every prime $p$.
