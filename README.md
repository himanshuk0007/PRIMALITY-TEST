Primality Test Using a Logarithmic Criterion

Overview:
This project presents a mathematical approach to identifying prime and composite integers using a logarithmic summation involving the fractional parts of integer-to-prime ratios.

The proposed criterion investigates the relationship between prime divisibility and the behaviour of a logarithmic function. It provides a mathematical characterization that distinguishes prime numbers from composite numbers through the finiteness or divergence of the associated expression.

Mathematical Formulation:
For an integer (N \geq 2), define
[
F(N)=\sum_{\substack{p<N\p\text{ prime}}}
\left|\log\left(\left{\frac{N}{p}\right}\right)\right|,
]
where (p) ranges over all primes less than (N), and
[
\left{\frac{N}{p}\right}
\frac{N}{p}-\left\lfloor\frac{N}{p}\right\rfloor
]
denotes the fractional part of (N/p).

The proposed characterization is:
- Prime case: If (N) is prime, then (F(N)) is finite.
- Composite case: If (N) is composite, then at least one prime divisor (p<N) makes the corresponding fractional part zero, resulting in a divergent logarithmic term.

Here, the composite case is interpreted using the extended-real convention that the corresponding expression is (+\infty).

Mathematical Idea:
The criterion is based on the fundamental property of prime divisibility:
[
p\mid N
\quad\Longleftrightarrow\quad
\left{\frac{N}{p}\right}=0.
]

Consequently, the logarithmic expression becomes singular when a prime divisor of (N) is encountered. When (N) is prime, no prime smaller than (N) divides it, so all terms in the finite sum are well-defined and finite.

Project Objectives:
- Develop a mathematical characterization of prime and composite integers.
- Investigate the relationship between fractional parts, divisibility and logarithmic behaviour.
- Establish a theoretical proof of the proposed criterion.
- Demonstrate the mathematical idea through a working web-based implementation.

Live Demonstration:
"Primality Test – Interactive Web Demonstration"

Research Scope:
This project is an independent mathematical investigation connecting elementary number-theoretic properties with logarithmic analysis. It focuses on the theoretical characterization and its computational demonstration. Computational efficiency and comparisons with established primality-testing algorithms are separate questions for further investigation.

Author,
Himanshu Kandpal

Independent Mathematical Investigation.
Research Interests: Number Theory, Mathematical Analysis and Computational Mathematics.
