# A uniform rank gap for Boolean matrices in odd characteristic

Edison Yi · 23 December 2026

Found with AI. See README.md for how it was produced and checked.

Bukh, Chao and Zheng suspect that the factor $`1/(36p^2)`$ in their Lemma 3.3 (Lemma 3.1 in the first arXiv version) can be improved to an absolute positive constant. We prove this. See [The Oddtown problem modulo a composite number, v2](https://arxiv.org/pdf/2509.00586v2), p. 3, after the block construction, and p. 12 for the precise lemma. All logarithms here have base two.

**Theorem.** Let $`M`$ be a $`k\times c`$ matrix with entries in $`\{0,1\}`$ and with pairwise distinct rows and pairwise distinct columns. Write $`d`$ for its rank over a field $`F`$ of characteristic different from two. If $`36\le d\le 3\log c`$, then

```math
                    d\ \ge\ \left(1+\frac1{359}\right)\log k .
```

For the question in the paper, $`F=\mathbb F_p`$ for an odd prime $`p`$ and $`d\ge36\log p`$, which implies $`d\ge36`$. The theorem gives the required conclusion with $`\varepsilon'=1/359`$ even before subtracting two from $`\log k`$.

The idea is to encode the rows and columns by two families of subsets of $`[d]`$. Each family is closed under taking subsets. The entrywise squaring identity for $`M`$ puts a common bound on how many pairs the two families can contain. Many columns require many pairs on the column side. The resulting missing pairs on the row side preclude almost all subsets.

## Two Boolean point sets

Choose a nonsingular $`d\times d`$ minor $`P=M[I,J]`$. Write $`U=M[:,J]`$ and $`V=M[I,:]^{\mathsf T}`$. Since the columns indexed by $`J`$ are a basis of the column space, determining their expansion coefficients on the rows $`I`$ gives

```math
                   M=U P^{-1}V^{\mathsf T}.
```

The rows of $`P`$ occur among the rows of $`U`$ and its columns among those of $`V`$, transposed, so the rows of each span $`F^d`$. Also, equal rows in $`U`$ would give equal rows of $`M`$, and equal rows in $`V`$ would give equal columns of $`M`$. Regarding the rows of $`U`$ and $`V`$ as column vectors gives sets $`X,Y\subseteq\{0,1\}^d`$ of sizes $`k,c`$, each spanning $`F^d`$. Adjoin the origin to each set if missing. With $`A=P^{-1}`$ the matrix

```math
                     B=(x^{\mathsf T}Ay)_{x\in X,\ y\in Y}
```

is still Boolean of rank $`d`$, since we have added only zero rows or columns.

## Greedy bases and graphs

For $`Z=X`$ or $`Y`$, consider the functions $`z_S=\prod_{i\in S} z_i`$ on $`Z`$, indexed by subsets of $`[d]`$. Scan them in increasing order of cardinality, breaking ties lexicographically by their indicator strings. Keep a function if it is outside the span of earlier ones. Denote the family of retained supports by $`\mathcal D_Z`$. It has exactly $`|Z|`$ members, since products of factors $`z_i`$ and $`1-z_i`$ give all point indicators, so the scanned functions span $`F^Z`$.

Suppose $`S`$ was skipped and $`T\cap S=\varnothing`$. Multiply the expression of $`z_S`$ in earlier functions by $`z_T`$. Every resulting function has support $`R\cup T`$ for some $`R`$ earlier than $`S`$, using $`z_i^2=z_i`$. Its cardinality is less than $`|S\cup T|`$ unless $`|R|=|S|`$ and $`R\cap T=\varnothing`$. In this last case adjoining $`T`$ preserves the lexicographic comparison. Thus $`S\cup T`$ is skipped as well. This proves closure under subsets.

The empty set and all singletons are retained, since $`Z`$ contains the origin and spans $`F^d`$. Let $`G_Z`$ be the graph on $`[d]`$ whose edges are the retained pairs, and write $`e_Z`$ for its number of edges. Every member of $`\mathcal D_Z`$ is a clique of $`G_Z`$, with the empty clique included.

Let $`W_Z`$ be the linear span of the symmetric matrices $`zz^{\mathsf T}`$ for $`z\in Z`$. Recording just the upper triangle identifies their span dimension with the rank of the matrix of evaluations of $`z_i z_j`$ for $`i\le j`$. The diagonal evaluations are the linear coordinates. All evaluations vanish at zero, so adding the constant raises the rank by exactly one. The greedy basis through degree two therefore gives

```math
                       \dim W_Z=d+e_Z .
```

## The quadratic pairing

The space of symmetric $`d\times d`$ matrices has dimension $`D=d(d+1)/2`$. On this space the bilinear form

```math
               (S,T)\ \longmapsto\ \operatorname{tr}(S A T A^{\mathsf T})
```

is nondegenerate. Indeed, $`T\mapsto A T A^{\mathsf T}`$ is invertible there. The ordinary trace pairing of symmetric matrices has diagonal weights one and off-diagonal weights two, all nonzero in $`F`$.

Evaluating this form at $`xx^{\mathsf T},yy^{\mathsf T}`$ gives $`(x^{\mathsf T}Ay)^2=x^{\mathsf T}Ay`$. Hence the restricted pairing on $`W_X\times W_Y`$ has rank $`d`$, since its matrix on spanning lists is $`B`$. The left kernel of the restriction has dimension at most $`D-\dim W_Y`$, the dimension of the full left annihilator of $`W_Y`$. Consequently

```math
 d\ \ge\ \dim W_X+\dim W_Y-D
       \ =\ 2d+e_X+e_Y-D ,
 \qquad
                   e_X+e_Y\ \le\ \binom d2 .
```

## Counting

If $`e_Y<d^2/72`$, each nonempty induced subgraph of $`G_Y`$ has a vertex of degree at most $`d/6`$. Indeed a graph of minimum degree $`\delta`$ has at least $`\delta(\delta+1)/2`$ edges, which is more than $`d^2/72`$ if $`\delta>d/6`$. Delete vertices in such an order. Every nonempty clique is determined by its first vertex and a subset of that vertex's remaining neighbors. Thus

```math
                c\ \le\ |Y|\ \le\ 1+d\,2^{d/6}\ <\ 2^{d/3}.
```

For the last inequality, $`2^{d/6}>d+1`$ at $`d=36`$ and the ratio $`2^{d/6}/(d+1)`$ increases thereafter, since $`2^{1/6}>1+1/37`$. This contradicts the hypothesis. Hence $`e_Y\ge d^2/72`$.

There are at least $`e_Y`$ missing edges in $`G_X`$. Take a maximal matching of missing edges of size $`q`$. Its $`2q`$ endpoints meet all missing edges, giving $`2qd\ge d^2/72`$ and $`q\ge d/144`$. In a clique we have only three choices on each matched pair. It follows that

```math
 k\ \le\ |X|\ \le\ 3^q 2^{d-2q}
      \ =\ 2^d(3/4)^q
      \ \le\ 2^{d-(2/5)(d/144)}
      \ =\ 2^{359d/360},
```

using $`(4/3)^5>4`$. This proves the theorem. $`\square`$

## Scope and provenance

This settles the uniform-constant question about Lemma 3.3. It leaves the sharp extremal function for composite Oddtown families undetermined. For a fixed modulus and large ground set, the Oddtown bound that would follow is already superseded by [Zhao](https://arxiv.org/abs/2608.05750), so the new content is the matrix lemma itself.

For a fixed prime and sufficiently large $`d`$, a version with an absolute constant appears to follow from known tools as well, through the submatrix lemma of [Bhowmick, Dvir and Lovett](https://arxiv.org/abs/1204.1367) with the theorem of [Gowers, Green, Manners and Tao](https://arxiv.org/abs/2404.02244). We have not found this written down and have not worked it out in full. What is given here is uniform in the prime, holds for all $`d\ge36`$ in the stated range, has an explicit constant and is elementary. The characteristic restriction is essential. Over $`\mathbb F_2`$, taking all vectors on each side of the dot product gives rank $`d`$ and $`2^d`$ distinct rows and columns.

The construction was prompted by the greedy divisibility bases in [the Gemini manuscript for Erdős #892](https://github.com/shubhamphal/erdos-892/blob/main/paper/erdos_892.tex). A squarefree divisor corresponds to a subset of primes. Its divisibility indicator is the associated monomial, and least common multiple becomes union. Here we apply this idea on both sides and couple the counts by the symmetric square. Downward closure of standard monomials and symmetric powers are classical. No claim of priority for those ingredients is intended. The proof uses no unverified tensor comparison theorem.
