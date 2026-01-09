# RSA Theory

RSA is an asymmetric key cryptosystem consisting of a public key $(e, n)$ and a private key $(d)$. These numbers hold that for all $0 < x \leq n$:
$$
(x^e)^d \mod n = x
$$
The encryption function would be $f_{e,n}(x) = x^e \mod n$ and the decryption function would be $g_{d,n}(y) = y^d \mod n$.<br>

## Mathematical background

### Euler's totient function $\phi(n)$

An integer $a > 1$ is said to be **prime** if it can only be divided by itself and 1.<br>
Two integers $a, b > 1$ are said to be **coprime**, or **relatively prime**, if the only positive integer that is a divisor of both of them is 1: $GCD(a, b) = 1$.<br>
<br>
**Euler's totient function,** $\phi(n)$, counts the positive integers up to a given integer $n$ that are relatively prime to $n$.<br>
1. For any prime number $p$: $\phi(p)=p-1$, since $\forall n \in [1,...,(p-1)]: GCD(p,n) = 1$.<br>
1. For two numbers $m,n$ that are relatively prime, $\phi(m \cdot n) = \phi(m)\cdot\phi(n)$.

**Euler's totient theorem**: if $n$ and $a$ are coprime, and $\phi(n)$ is Euler's totient function, then:
$$
a^{\phi(n)} \equiv 1 \mod n
$$

### Modular multiplicative inverse

For $m \in N, 0 < a < m$, a modular multiplicative inverse of $a$ with respect to $m$ is an integer $0 < x < m$ that holds:

$$
ax \equiv 1 \mod m
$$

Of course, a solution only exists iff $GCD(a,m)=1$. Furthermore, when this condition holds, there is exactly one solution.

**Bézout's identity:** Let $a,b \in N$, $GCD(a,b)=d$. Then there exist integers $x,y$ s.t. $ax+by=d$.<br>
We can rewrite this identity:

$$
ax+my=GCD(a,m)=1
\iff
ax-1=(-y)m
\iff
ax \equiv 1 \mod m
$$

To find the modular inverse of $a$, we use the **extended Euclidean algorithm**. Given $a,b$, this algorithm first finds $GCD(a,b)$, and the extended version also finds $x,y$. For $a,b$ that are coprime, $x$ would be the modular multiplicative inverse of $a$ with respect to $m$.

In big O notation, this algorithm runs in time $O(log^2(m))$.

## The RSA Key Generation

The keys for the RSA algorithm are generated in the following way:<br>

1. Choose two large prime numbers $p, q$.
1. Compute $n = p \cdot q$.
1. Compute $\phi(n)$, where $\phi$ is the Euler totient function. Since $p,q$ are coprime: $\phi(n)=\phi(p)\phi(q)=(p-1)(q-1)$.
1. Choose an integer $e$ such that $2 < e < \phi(n)$ and $GCD(e, \phi(n)) = 1$; that is, $e$ and $\phi(n)$ are coprime. The simplest method is to assign $e$ a prime number and check that it is relatively prime to $\phi(n)$.
1. Determine $d$ as the modular multiplicative inverse of $e \mod \phi(n)$. This can be done using the extended Euclidean algorithm.

### The security of RSA

The security of the RSA cryptosystem stems from the fact that the only two ways of finding the decription method are computationally hard. The two ways are:

1. Factor the modulus $n$ into $p,q$, and compute $\phi(n)=(p-1)\cdot(q-1)$. Then, $d$ can be found as the modular inverse of $e$ with respect to $\phi(n)$.
1. Finding the $e^{th}$ root of an arbitrary number, modulo $n$. This is known as **the RSA problem.** No efficient method for solving this problem is known; the most efficient method is by first factoring the modulus N (as discussed in bullet 1).

### Padding schemes

TODO

## Common RSA failures

In theory, the RSA cryptosystem is secure, assuming $p,q$ are chosen at random from a large space of possibilities. The following are common ways that real-world implementations expose vulnerabilities in the encryption-decryption mechanism.

### Shared primes across moduli

Given two public keys, $(e_1,n_1),(e_2,n_2)$, if the two moduli $n_1,n_2$ **share a prime factor $p$, an attacker can find this common prime by calculating $GCD(n_1,n_2)$:

$$
p = GCD(n_1,n_2)
$$

Once $p$ is known, the other prime factors can be found through simple division:

$$
q_1 = n_1 \div  p \newline
q_2 = n_2 \div p
$$

The common causes for shared primes are the use of wak or predictable RNGs, as well as reusing default primes across many different devices or applications.

### Fermat Attack on RSA

(Böck, [2023](https://eprint.iacr.org/2023/026.pdf))

Every odd number can be represented as a difference of two squares:

$$
n = a^2 - b^2
$$

That difference is algebraically factorable as $(a+b)(a-b)$. For the RSA modulus $n=p \cdot q$, this means that $p=(a+b),q=(a-b)$.<br>
If the difference $p-q = 2b$ is quite small, one can use Fermat's factorization algorithm to calculate them efficiently:

```
FermatFactor(N): // N should be odd
    a ← ceiling(sqrt(N))
    b2 ← a*a - N
    repeat until b2 is a square:
        a ← a + 1
        b2 ← a*a - N 
    return a - sqrt(b2) // or a + sqrt(b2)
```

### Small public exponent

### Non-comprime moduli

### Insufficient key sizes

## Threat model: attacker has **only public keys**
