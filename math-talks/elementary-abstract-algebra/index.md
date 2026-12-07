---
layout: default
title: "Elementary Abstract Algebra: Groups, Rings and Fields"
permalink: /math-talks/elementary-abstract-algebra/
toc: true
---

# Elementary Abstract Algebra: Groups, Rings and Fields

Abstract algebra studies rules instead of numbers. A package of rules receives a name (group, ring, field), and every theorem proved from those rules alone holds at once in every system that obeys them. This talk starts from the familiar rules of the integers and proves everything else from them.

## 1 The Rules of the Integers

The following rules for $$\mathbb{Z}$$ are taken without proof. Here $$\mathbb{N} = \{1, 2, 3, \dots\}$$ denotes the positive integers.

**Addition and multiplication.** For all $$a, b, c \in \mathbb{Z}$$:

- **A1** $$(a+b)+c = a+(b+c)$$ and $$(ab)c = a(bc)$$.
- **A2** $$a+b = b+a$$ and $$ab = ba$$.
- **A3** $$a(b+c) = ab + ac$$.
- **A4** $$a + 0 = a$$.
- **A5** $$a \cdot 1 = a$$, and $$1 \neq 0$$.
- **A6** $$a + (-a) = 0$$.

**Order.**

- **A7** If $$a, b \in \mathbb{N}$$, then $$a + b \in \mathbb{N}$$ and $$ab \in \mathbb{N}$$. Moreover, for every $$a \in \mathbb{Z}$$ exactly one of $$a \in \mathbb{N}$$, $$a = 0$$, $$-a \in \mathbb{N}$$ holds.
- **A8** (Well-ordering) Every non-empty subset $$S \subseteq \mathbb{N}$$ has a least element.

Note that $$a \cdot 0 = 0$$ is not on the list: it will be a theorem.

## 2 Groups

**Definition 2.1 (Group).** A *group* is a set $$G$$ with an operation $$*$$ such that

- **G1** (closure) $$a, b \in G \Rightarrow a * b \in G$$;
- **G2** (associativity) $$(a * b) * c = a * (b * c)$$;
- **G3** (identity) there is $$e \in G$$ with $$e * a = a * e = a$$ for every $$a \in G$$;
- **G4** (inverses) every $$a \in G$$ has some $$a' \in G$$ with $$a * a' = a' * a = e$$.

The group is *abelian* if moreover $$a * b = b * a$$ for all $$a, b \in G$$.

Rules A1, A4 and A6 for addition say exactly that $$(\mathbb{Z}, +)$$ is a group; with A2 it is abelian. The rules say nothing about what the elements are.

**Examples 2.2.** The following are abelian groups:

- $$(\mathbb{Z}, +)$$ with $$e = 0$$ and $$a' = -a$$;
- $$(\mathbb{Q}, +)$$ with $$e = 0$$ and $$a' = -a$$;
- $$(\mathbb{Q} \setminus \{0\}, \cdot)$$ with $$e = 1$$ and $$a' = 1/a$$.

**Non-examples 2.3.**

- $$(\mathbb{N}, +)$$: G3 fails, since $$0 \notin \mathbb{N}$$.
- $$(\mathbb{Z}, \cdot)$$: G4 fails, since no integer $$b$$ has $$2b = 1$$.
- $$(\mathbb{Q}, \cdot)$$: G4 fails, since $$0 \cdot b = 0 \neq 1$$ for every $$b$$.

The following are proved from G1–G4 only, so they hold in every group.

**Proposition 2.4 (The identity is unique).** If $$e$$ and $$e'$$ both satisfy G3, then $$e = e'$$.

*Proof.* Apply G3 for $$e$$ with $$a = e'$$, then G3 for $$e'$$ with $$a = e$$:

$$e' = e' * e = e. \qquad \blacksquare$$

**Proposition 2.5 (Inverses are unique).** If $$a * a' = a' * a = e$$ and $$a * a'' = a'' * a = e$$, then $$a' = a''$$.

*Proof.*

$$a'' = a'' * e = a'' * (a * a') = (a'' * a) * a' = e * a' = a',$$

using G3, the definition of $$a'$$, G2, the definition of $$a''$$, and G3. $$\blacksquare$$

From now on the inverse of $$a$$ is written $$a^{-1}$$.

**Proposition 2.6 (Cancellation).** If $$a * b = a * c$$, then $$b = c$$.

*Proof.* Multiply both sides on the left by $$a^{-1}$$ and regroup with G2:

$$b = e * b = (a^{-1} * a) * b = a^{-1} * (a * b) = a^{-1} * (a * c) = (a^{-1} * a) * c = e * c = c. \qquad \blacksquare$$

## 3 Rings

**Definition 3.1 (Ring).** A *ring* is a set $$R$$ with two operations $$+$$ and $$\cdot$$ such that

- **R1** $$(R, +)$$ is an abelian group, with identity $$0$$ and inverse $$-a$$;
- **R2** $$a, b \in R \Rightarrow ab \in R$$, and $$(ab)c = a(bc)$$;
- **R3** $$a(b+c) = ab + ac$$ and $$(a+b)c = ac + bc$$.

A *ring with 1* also has an element $$1$$ with $$1 \cdot a = a \cdot 1 = a$$ for every $$a$$. A ring is *commutative* if $$ab = ba$$ for all $$a, b$$.

Some books include $$1$$ in the definition of a ring. The even integers $$2\mathbb{Z}$$ satisfy R1–R3 but have no $$1$$: from $$2k \cdot 2 = 2$$ we would need $$k = 1/2$$. Every ring from Section 4 on has a $$1$$, because units, unit groups and fields need it.

**Examples 3.2.**

- $$\mathbb{Z}$$ and $$\mathbb{Q}$$ are commutative rings with $$1$$; for $$\mathbb{Z}$$ this is exactly A1–A6.
- The $$2 \times 2$$ real matrices form a ring with $$1$$ (the ring rules are checked by expanding entries), and it is not commutative. With

$$A = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}, \qquad B = \begin{pmatrix} 0 & 0 \\ 1 & 0 \end{pmatrix},$$

we get

$$AB = \begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix} \neq \begin{pmatrix} 0 & 0 \\ 0 & 1 \end{pmatrix} = BA.$$

**Definition 3.3 (Congruence; $$\mathbb{Z}_m$$).** For an integer $$m > 1$$, write $$a \equiv b \pmod m$$ when $$m \mid a - b$$. The ring $$\mathbb{Z}_m$$ consists of the integers with congruent integers regarded as equal. For example $$\mathbb{Z}_7 = \{0, 1, \dots, 6\}$$, where $$5 + 4 = 2$$ and $$3 \cdot 5 = 1$$. That every integer is congruent to exactly one of $$0, 1, \dots, m-1$$ is long division, proved in Section 6.

**Proposition 3.4 (Arithmetic mod $$m$$ is well defined).** If $$a \equiv a'$$ and $$b \equiv b' \pmod m$$, then $$a + b \equiv a' + b'$$ and $$ab \equiv a'b' \pmod m$$.

*Proof.* By assumption $$m$$ divides $$a - a'$$ and $$b - b'$$. Then

$$(a+b) - (a'+b') = (a - a') + (b - b'),$$

$$ab - a'b' = ab - ab' + ab' - a'b' = a(b - b') + b'(a - a'),$$

and both right-hand sides are multiples of $$m$$. $$\blacksquare$$

So the answer never depends on which representatives are chosen, and every ring rule true in $$\mathbb{Z}$$ carries over: $$\mathbb{Z}_m$$ is a commutative ring with $$1$$.

The following are proved from R1–R3 only, so they hold in every ring.

**Proposition 3.5.** In any ring, for all $$a, b$$:

1. $$a \cdot 0 = 0$$;
2. $$a(-b) = -(ab)$$ and $$(-a)b = -(ab)$$;
3. $$(-a)(-b) = ab$$. In particular $$(-1)(-1) = 1$$ in a ring with $$1$$.

*Proof.*

1. By R1 and R3, $$a \cdot 0 = a(0 + 0) = a \cdot 0 + a \cdot 0$$. Since $$a \cdot 0 = a \cdot 0 + 0$$, cancellation in the group $$(R, +)$$ (Proposition 2.6) gives $$a \cdot 0 = 0$$.
2. By R3 and part 1, $$ab + a(-b) = a\big(b + (-b)\big) = a \cdot 0 = 0$$. So $$a(-b)$$ is an additive inverse of $$ab$$, and by uniqueness of inverses (Proposition 2.5) $$a(-b) = -(ab)$$. The same argument with $$(a + (-a))b = 0$$ gives $$(-a)b = -(ab)$$.
3. By part 2 twice, $$(-a)(-b) = -\big(a(-b)\big) = -\big(-(ab)\big)$$. Since $$-(ab) + ab = 0$$, the element $$ab$$ is the inverse of $$-(ab)$$, so $$-\big(-(ab)\big) = ab$$. $$\blacksquare$$

“Minus times minus is plus” is therefore a theorem about every ring: it holds in $$\mathbb{Z}$$, in $$\mathbb{Z}_m$$ and for matrices.

## 4 Units and Zero Divisors

From now on every ring has a $$1$$.

**Definition 4.1.** In a ring $$R$$:

- $$a$$ is a *unit* if $$ab = ba = 1$$ for some $$b \in R$$; we write $$b = a^{-1}$$;
- $$a$$ is a *zero divisor* if $$a \neq 0$$ and $$ab = 0$$ for some $$b \neq 0$$.

**Example 4.2.** In $$\mathbb{Z}_8$$:

- $$1, 3, 5, 7$$ are units, since $$1 \cdot 1 = 1$$, $$3 \cdot 3 = 9 = 1$$, $$5 \cdot 5 = 25 = 1$$ and $$7 \cdot 7 = 49 = 1$$;
- $$2, 4, 6$$ are zero divisors, since $$2 \cdot 4 = 8 = 0$$, $$4 \cdot 2 = 0$$ and $$6 \cdot 4 = 24 = 0$$.

**Proposition 4.3.** A unit is never a zero divisor.

*Proof.* Let $$a$$ be a unit and $$ab = 0$$. Then, by R2 and Proposition 3.5,

$$b = 1 \cdot b = (a^{-1} a) b = a^{-1}(ab) = a^{-1} \cdot 0 = 0. \qquad \blacksquare$$

**Proposition 4.4 (The unit group).** The units of $$R$$, written $$R^\times$$, form a group under multiplication. If $$R$$ is commutative, $$R^\times$$ is abelian.

*Proof.* We check G1–G4.

- **G1.** If $$a, b \in R^\times$$, then $$(ab)(b^{-1}a^{-1}) = a(bb^{-1})a^{-1} = a a^{-1} = 1$$, and likewise $$(b^{-1}a^{-1})(ab) = 1$$. So $$ab \in R^\times$$.
- **G2.** Associativity is R2.
- **G3.** $$1 \cdot 1 = 1$$, so $$1 \in R^\times$$, and it is the identity.
- **G4.** If $$a \in R^\times$$, then $$a^{-1}$$ is a unit with inverse $$a$$. $$\blacksquare$$

We write $$U_m = (\mathbb{Z}_m)^\times$$; for example $$U_8 = \{1, 3, 5, 7\}$$. Note that all of $$\mathbb{Z}_m$$ is not a group under multiplication, because $$0$$ has no inverse.

## 5 Fields and Integral Domains

**Definition 5.1.** Let $$R$$ be a commutative ring with $$1 \neq 0$$.

- $$R$$ is an *integral domain* if it has no zero divisors.
- $$R$$ is a *field* if every $$a \neq 0$$ is a unit.

So the classes are nested: rings $$\supset$$ commutative rings $$\supset$$ integral domains $$\supset$$ fields. Examples: $$2 \times 2$$ matrices form a ring that is not commutative; $$\mathbb{Z}_6$$ and $$\mathbb{Z}_8$$ are commutative but not integral domains ($$2 \cdot 3 = 0$$ in $$\mathbb{Z}_6$$); $$\mathbb{Z}$$ is an integral domain (Proposition 6.3) but not a field; $$\mathbb{Q}$$ is a field.

**Proposition 5.2.** Every field is an integral domain.

*Proof.* In a field every non-zero element is a unit, and by Proposition 4.3 no unit is a zero divisor. $$\blacksquare$$

The big question of the talk: **for which $$m$$ is $$\mathbb{Z}_m$$ a field?** Ring rules alone cannot answer it; we need the order rules A7 and A8 of the integers.

## 6 Order, Long Division and Bézout

**Definition 6.1.** Write $$a < b$$ when $$b - a \in \mathbb{N}$$. By A7, exactly one of $$a < b$$, $$a = b$$, $$b < a$$ holds. Let $$\lvert a \rvert$$ be whichever of $$a$$, $$-a$$ lies in $$\mathbb{N} \cup \{0\}$$.

**Proposition 6.2.** $$1 \in \mathbb{N}$$, and every $$n \in \mathbb{N}$$ satisfies $$n \ge 1$$.

*Proof.* Since $$1 \neq 0$$, A7 gives $$1 \in \mathbb{N}$$ or $$-1 \in \mathbb{N}$$. If $$-1 \in \mathbb{N}$$, then by A7 and Proposition 3.5, $$1 = (-1)(-1) \in \mathbb{N}$$ as well, so both $$1$$ and $$-1$$ lie in $$\mathbb{N}$$, contradicting A7. Hence $$1 \in \mathbb{N}$$.

Now let $$s$$ be the least element of $$\mathbb{N}$$ (A8) and suppose $$s < 1$$, that is, $$1 - s \in \mathbb{N}$$. Then $$s^2 \in \mathbb{N}$$ and $$s - s^2 = s(1 - s) \in \mathbb{N}$$ by A7, so $$s^2 < s$$, contradicting the minimality of $$s$$. Hence $$s \ge 1$$. $$\blacksquare$$

**Proposition 6.3.** $$\mathbb{Z}$$ is an integral domain.

*Proof.* Let $$a, b \neq 0$$. By A7, $$\pm a \in \mathbb{N}$$ and $$\pm b \in \mathbb{N}$$ for suitable signs, so by Proposition 3.5 the product $$ab$$ equals $$\pm$$ (a product of two elements of $$\mathbb{N}$$). By A7 that product lies in $$\mathbb{N}$$, so $$ab \in \mathbb{N}$$ or $$-ab \in \mathbb{N}$$, and by A7 again $$ab \neq 0$$. $$\blacksquare$$

**Theorem 6.4 (Long division).** If $$a \neq 0$$, then for every $$b$$ there are integers $$q, r$$ with

$$b = aq + r, \qquad 0 \le r < \lvert a \rvert.$$

*Proof.* Consider

$$T = \{\, b - ak : k \in \mathbb{Z},\ b - ak \ge 0 \,\}.$$

*$$T$$ is non-empty.* Choose $$k = -\lvert b \rvert$$ if $$a > 0$$ and $$k = \lvert b \rvert$$ if $$a < 0$$; then $$-ak = \lvert a \rvert \lvert b \rvert \ge \lvert b \rvert$$ by Proposition 6.2, so $$b - ak \ge b + \lvert b \rvert \ge 0$$.

*Choose $$r$$.* If $$0 \in T$$, take $$r = 0$$. Otherwise $$T \subseteq \mathbb{N}$$, and by A8 it has a least element $$r = b - ak$$; set $$q = k$$.

*Check $$r < \lvert a \rvert$$.* If $$r \ge \lvert a \rvert$$, then $$r - \lvert a \rvert = b - a(k \pm 1) \ge 0$$ (with the sign of $$a$$) is an element of $$T$$ smaller than $$r$$, a contradiction. $$\blacksquare$$

For example, $$49 = 1 \cdot 35 + 14$$.

**Theorem 6.5 (Bézout).** Let $$a, b$$ be integers, not both $$0$$. The smallest positive integer of the form $$ax + by$$ with $$x, y \in \mathbb{Z}$$ is $$\gcd(a, b)$$. In particular there are $$x_0, y_0$$ with

$$\gcd(a, b) = a x_0 + b y_0.$$

*Proof.* Let $$S = \{\, ax + by > 0 : x, y \in \mathbb{Z} \,\}$$. Since $$a \cdot a + b \cdot b > 0$$, the set $$S$$ is non-empty, so by A8 it has a least element $$s = a x_0 + b y_0$$.

*$$s$$ divides $$a$$.* By long division, $$a = qs + r$$ with $$0 \le r < s$$. Then $$r = a - q(a x_0 + b y_0) = a(1 - q x_0) + b(-q y_0)$$ has the form $$ax + by$$. If $$r > 0$$, then $$r \in S$$ and $$r < s$$, contradicting minimality; so $$r = 0$$ and $$s \mid a$$. The same argument gives $$s \mid b$$.

*Every common divisor divides $$s$$.* If $$c \mid a$$ and $$c \mid b$$, then $$c \mid a x_0 + b y_0 = s$$, so $$c \le s$$.

Hence $$s$$ is the greatest common divisor. $$\blacksquare$$

For example, $$7 = \gcd(49, 35) = 3 \cdot 35 - 2 \cdot 49$$.

## 7 Which $$\mathbb{Z}_m$$ Are Fields?

**Theorem 7.1 (Units mod $$m$$).** Every $$x \neq 0$$ in $$\mathbb{Z}_m$$ is either a unit or a zero divisor, and

$$x \in U_m \iff \gcd(x, m) = 1.$$

*Proof.* ($$\Leftarrow$$) If $$\gcd(x, m) = 1$$, Bézout gives $$ax + my = 1$$ for some integers $$a, y$$. Reading this in $$\mathbb{Z}_m$$, where $$m = 0$$, gives $$ax = 1$$, so $$x$$ is a unit.

($$\Rightarrow$$) Suppose $$d = \gcd(x, m) > 1$$. Write $$m = du$$ and $$x = dv$$ with $$0 < u < m$$. Then $$xu = dvu = v(du) = vm = 0$$ in $$\mathbb{Z}_m$$, while $$u \neq 0$$ in $$\mathbb{Z}_m$$. So $$x$$ is a zero divisor, and by Proposition 4.3 it is not a unit. $$\blacksquare$$

For example, $$U_8 = \{1, 3, 5, 7\}$$ are exactly the residues coprime to $$8$$. We write $$\varphi(m) = \lvert U_m \rvert$$ for the number of units.

**Theorem 7.2.** For $$m > 1$$,

$$\mathbb{Z}_m \text{ is a field} \iff m \text{ is prime}.$$

*Proof.* ($$\Leftarrow$$) Let $$p$$ be prime and $$0 < x < p$$. The only positive divisors of $$p$$ are $$1$$ and $$p$$, and $$p \nmid x$$, so $$\gcd(x, p) = 1$$. By Theorem 7.1, $$x$$ is a unit. Hence every non-zero element is a unit.

($$\Rightarrow$$) If $$m = ab$$ with $$1 < a, b < m$$, then $$a, b \neq 0$$ in $$\mathbb{Z}_m$$ but $$ab = 0$$. So $$\mathbb{Z}_m$$ has zero divisors, and by Proposition 5.2 it is not a field. $$\blacksquare$$

For example, $$\mathbb{Z}_7$$ is a field, while $$\mathbb{Z}_6$$ is not, because $$2 \cdot 3 = 0$$. In particular $$U_p$$ has $$p - 1$$ elements.

## 8 Finite Abelian Groups and Fermat’s Little Theorem

**A shuffle.** In the group $$U_7 = \{1, 2, 3, 4, 5, 6\}$$, multiply every element by $$3$$:

$$3 \cdot 1,\ 3 \cdot 2,\ 3 \cdot 3,\ 3 \cdot 4,\ 3 \cdot 5,\ 3 \cdot 6 \;=\; 3,\ 6,\ 2,\ 5,\ 1,\ 4.$$

The same six elements appear in a new order. Multiplying both lists,

$$1 \cdot 2 \cdots 6 = 3^6 \cdot (1 \cdot 2 \cdots 6) \quad \text{in } \mathbb{Z}_7,$$

and cancelling the unit $$1 \cdot 2 \cdots 6$$ gives $$3^6 = 1$$. The same argument works in any finite abelian group.

**Theorem 8.1.** Let $$G$$ be an abelian group with $$n$$ elements. Then $$x^n = e$$ for every $$x \in G$$, where $$x^n = x * x * \cdots * x$$ ($$n$$ factors).

*Proof.* Write $$G = \{g_1, \dots, g_n\}$$.

1. The map $$a \mapsto x * a$$ is one-to-one: if $$x * a = x * b$$, then $$a = b$$ by cancellation (Proposition 2.6).
2. A one-to-one map from a finite set to itself hits every element, so $$x * g_1, \dots, x * g_n$$ is the list $$g_1, \dots, g_n$$ in some order.
3. Since $$G$$ is abelian, the factors of a product can be regrouped and reordered freely, so
$$(x * g_1) * \cdots * (x * g_n) = x^n * (g_1 * \cdots * g_n) = x^n * P,$$
where $$P = g_1 * \cdots * g_n$$.
4. By step 2 the left side is the product of the same elements as $$P$$, so it equals $$P$$. Thus $$x^n * P = P = e * P$$, and cancellation gives $$x^n = e$$. $$\blacksquare$$

**Corollary 8.2 (Euler).** If $$\gcd(x, m) = 1$$, then $$x^{\varphi(m)} \equiv 1 \pmod m$$.

*Proof.* By Theorem 7.1, $$x \in U_m$$, which is an abelian group (Proposition 4.4) with $$\varphi(m)$$ elements. Apply Theorem 8.1. $$\blacksquare$$

**Corollary 8.3 (Fermat’s little theorem).** If $$p$$ is prime and $$p \nmid x$$, then $$x^{p-1} \equiv 1 \pmod p$$.

*Proof.* By Theorem 7.2, $$\mathbb{Z}_p$$ is a field, so $$U_p$$ has $$p - 1$$ elements; apply Corollary 8.2. $$\blacksquare$$

**Example 8.4.** Compute $$3^{100} \bmod 7$$. By Fermat, $$3^6 \equiv 1$$, and $$100 = 6 \cdot 16 + 4$$, so

$$3^{100} = (3^6)^{16} \cdot 3^4 \equiv 3^4 = 81 \equiv 4 \pmod 7.$$

## 9 Isomorphism and the Chinese Remainder Theorem

**Definition 9.1 (Isomorphism).** Rings $$R$$ and $$S$$ are *isomorphic*, written $$R \cong S$$, if there is a bijection $$f : R \to S$$ with

$$f(a + b) = f(a) + f(b), \qquad f(ab) = f(a) f(b).$$

Isomorphic rings are the same ring in disguise. The *product ring* $$\mathbb{Z}_{n_1} \times \mathbb{Z}_{n_2}$$ consists of pairs, added and multiplied coordinate by coordinate.

**Theorem 9.2 (Chinese Remainder Theorem).** If $$\gcd(n_1, n_2) = 1$$, then

$$\mathbb{Z}_{n_1 n_2} \cong \mathbb{Z}_{n_1} \times \mathbb{Z}_{n_2} \quad \text{via} \quad f(x) = (x \bmod n_1,\ x \bmod n_2).$$

*Proof.*

1. *$$f$$ is well defined and respects $$+$$ and $$\cdot$$.* If $$x \equiv x' \pmod{n_1 n_2}$$, then $$x \equiv x'$$ modulo $$n_1$$ and modulo $$n_2$$, so $$f(x)$$ does not depend on the representative. Each coordinate is arithmetic mod $$n_i$$, which is well defined by Proposition 3.4.
2. *$$f$$ is one-to-one.* Suppose $$f(x) = f(y)$$. Then $$n_1 \mid y - x$$, say $$y - x = n_1 t$$, and $$n_2 \mid n_1 t$$. By Bézout, $$n_1 u + n_2 v = 1$$ for some integers $$u, v$$, so
$$t = n_1 t u + n_2 t v.$$
Both terms on the right are multiples of $$n_2$$, so $$n_2 \mid t$$, and therefore $$n_1 n_2 \mid y - x$$, that is, $$x = y$$ in $$\mathbb{Z}_{n_1 n_2}$$.
3. *$$f$$ is onto.* Both sides have $$n_1 n_2$$ elements, and a one-to-one map between finite sets of the same size is a bijection. $$\blacksquare$$

Coprimality is needed: $$\mathbb{Z}_4 \to \mathbb{Z}_2 \times \mathbb{Z}_2$$ sends both $$0$$ and $$2$$ to $$(0, 0)$$.

**Example 9.3.** For $$\mathbb{Z}_{15} \cong \mathbb{Z}_3 \times \mathbb{Z}_5$$, place each $$x \in \{0, \dots, 14\}$$ in row $$x \bmod 3$$ and column $$x \bmod 5$$. Every cell receives exactly one number:

| row $$x \bmod 3$$, column $$x \bmod 5$$ | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| **0** | 0 | 6 | 12 | 3 | 9 |
| **1** | 10 | 1 | 7 | 13 | 4 |
| **2** | 5 | 11 | 2 | **8** | 14 |

To find $$x$$ with $$x \equiv 2 \pmod 3$$ and $$x \equiv 3 \pmod 5$$, use $$5 \cdot 2 \equiv 1 \pmod 3$$ and $$3 \cdot 2 \equiv 1 \pmod 5$$: the number $$10$$ is $$1$$ mod $$3$$ and $$0$$ mod $$5$$, and $$6$$ is $$0$$ mod $$3$$ and $$1$$ mod $$5$$. Hence

$$x = 2 \cdot 10 + 3 \cdot 6 = 38 \equiv 8 \pmod{15}.$$

## 10 Summary

Each theorem was proved at the most general level where it holds, and every example inherits it.

- **Groups:** the identity and inverses are unique; cancellation; in an abelian group with $$n$$ elements, $$x^n = e$$.
- **Rings:** $$a \cdot 0 = 0$$; $$(-a)(-b) = ab$$; the units form a group.
- **Fields:** no zero divisors; $$\mathbb{Z}_m$$ is a field exactly when $$m$$ is prime; $$x^{p-1} \equiv 1 \pmod p$$.
- **The integers specifically:** the order rules A7 and A8 were needed only for long division and Bézout.

**Question.** Is $$\mathbb{Z}_m \setminus \{0\}$$ a group under multiplication? *Answer:* exactly when $$m$$ is prime. If $$m$$ is prime, $$\mathbb{Z}_m$$ is a field, so every non-zero element is a unit; otherwise closure fails, as $$2 \cdot 3 = 0$$ in $$\mathbb{Z}_6$$.
