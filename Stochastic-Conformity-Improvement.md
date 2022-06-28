This algorithm directly builds on the ideas from [MCI](https://github.com/akilmarshall/procedural-image-generation/wiki/Minimum-Conformity-Improvement), with the goals of:

* producing "good" images quickly
* maintaining a high rate of improvement over the life of the algorithm, terminating otherwise.

MCI started with random images and attempted to manipulate them into better images. In retrospect beginning with a random input is not conducive to the 
algorithms performance, instead of "building" an image it is instead "correcting" the error present in the stochastic start state. [introduce sparse image and undefined tiles]

Stochastic Conformity Improvement (SCI) will instead use two distinct operations on images **expand** and **refine**. expand selects from the undefined tiles and makes informed decisions while refine select from the defined tiles and improves image fitness.

## expand

Consider the set `$U_\mathbb{I}=\{t_{x,y}\mid t=\empty, t\in\mathbb{I}\}$` of undefined tiles in `$\mathbb{I}$`. The goal of the expand operation is to identify `$t\in U$` such that `$t$` maximizes/minimizes `$\mathcal{P}(t)\in (0, |\mathbb{T}|]$`. That tile is then conformed (with the potential `$\mathcal{P}$` function).

### potential function

the potential function `$\mathcal{P}:U\to \{t\mid t\in \bigcap{}_k; t\in T\}$` analyzes a tiles neighbors and returns a set containing the max/min (denoted `$\mathcal{P}_+$` and `$\mathcal{P}_-$` respectively) number of tiles that can be placed at `$(x, y)$` using as many neighbors as possible to do the inference.

Additionally I must introduce the function `$\mathcal{H}_\mathbb{I}:\mathbb{T}\to \left\{(t_{i, j}, d)\mid i = x + 1\text{ or } i = x - 1\text{ or }j = y + 1\text{ or } j = y - 1;d\in\mathbb{D}\right\}$` that takes a tile and computes a list of it's neighbors with the direction from the neighbor's vantage (simplifies the expression of the potential function, however this is the first time another point of view has been introduced)

#### case `$|\mathcal{H}(t_{x, y})|=0$`

Degenerate case

```math
\mathcal{P}(t_{x,y}) = \{\}
```

#### case `$|\mathcal{H}(t_{x, y})|=1$`

Base case

```math
\mathcal{P}(t_{x,y}) = \bigcap_{\mathcal{H}(t_{x, y})} \mathcal{N}(t, d)
```

#### case `$|\mathcal{H}(t_{x, y})|=n$`

General case. Let 
```math
\bigcap_n=\bigcap_{\mathcal{H}(t_{x, y})} \mathcal{N}(t, d)
```

then, 

```math
\mathcal{P}(t_{x,y}) = 
\begin{cases}
\bigcap_n &\text{if } \bigcap_n \neq \empty \\
\bigcap_{n-1} &\text{otherwise}
\end{cases}.
```

In the otherwise case, over the `$n$` options of `$\bigcap_{n-1}$` (1 neighbor omitted) identify the neighbor `$(t, d)$` that (maximizes/minimizes) the available tiles in the interval `$[1, |\mathbb{T}|]$`.

### Conformity from potential

For undefined tiles the notion of conformity comes directly from the potential function `$\mathcal{P}$`.

```math
\mathbb{C}(\empty_{x, y})=\sigma(\mathcal{P}(\empty_{x, y})).
```

(`$\sigma$` picks a tile weighted by some distribution)

## refine

---

Initialize from a sparse image with only a few tiles defined. However, the domain of the [conformity](https://github.com/akilmarshall/procedural-image-generation/wiki/Genetic-Algorithms#conformity-function) function is `$\mathbb{T}$` and not `$\{\mathbb{T}\cup \empty\}$`. So I will extend the definition of the conformity function here,

```math
\mathbb{C}^\prime(t) = 
\begin{cases}
\mathbb{C}(t) &\text{if }t\in\mathbb{T}, \\
\empty & \text{otherwise}
\end{cases}.
```

(For convenience `$\mathbb{C}^\prime$` will be referred to as `$\mathbb{C}$` for the rest of this page)

The image of `$\mathbb{C}$` is now `$\{0, 1, 2, 3, 4\}\cup \empty$`

Previously it was a natural notion to force conformity from a tile to it's neighborhood; from that tile's neighbor function simply pick new neighbors from the correct pool. However now that each tile location may or may not be defined it is not so obvious.

When a tile is undefined in `$\{0, 1, 2, 3, 4\}$` of it's neighbor's will be defined, let us examine each case:

### 0 Neighbors

Nothing should happen the algorithm has no information and shall not make a purely stochastic action.

### 1 Neighbor

Set the tile `$t$` from a stochastic choice from the defined neighbor.

```python
t = choice(nids(nid, d))
```

### 2 Neighbors

For two neighbors `$(n_a, d_a)$` and `$(n_b, d_b)$` (their id and direction towards the undefined tile), compute their intersection `$\mathcal{N}(n_a, d_a)\cap \mathcal{N}(n_b, d_b)$`. If it is non empty define `$t$` randomly from the intersection, otherwise one of two actions are to be taken:

1. Set the neighbor with the smaller choice pool to `$\empty$` go to 1 Neighbor
2. Set the neighbor with the larger choice pool to `$\empty$` go to 1 Neighbor

At the time of writing I am unsure which is the better choice to make and thus it is now a hyper parameter.

### 3+ Neighbors

For three neighbors `$(n_a, d_a), (n_b, d_b), (n_c, d_c)$` compute the intersection `$\mathcal{N}(n_a, d_a)\cap \mathcal{N}(n_b, d_b)\cap \mathcal{N}(n_c, d_c)$`. If it is non empty define `$t$` randomly from the intersection, otherwise check if the intersection of any two neighbors is nonzero (of the choices pick the the pair with the maximum or minimum choices?) set the excluded neighbor to `$\empty$` and go to 2 Neighbor if no such pair exists choose the neighbor with the (least/most) choices and set it to `$\empty$` and go to 2 Neighbors.

For more than three neighbors the general pattern repeats, analyse the intersections attempt to make an easy choice otherwise regress to a simpler case.

## 

With the above modifications to the vocabulary I can now introduce the SCI algorithm:

1. begin with a sparse input image `$\text{I}\in\mathbb{M}_{n\times m}(\mathbb{T})$`
2. select the tile with minimum conformity or halt (all conforming)
3. force conformity(max/min) on the tile and or it's neighborhood
4. goto 2.

Specifically there are two variants of the algorithms `$\text{SCI}_{\text{max}}$` and `$\text{SCI}_{\text{min}}$`.