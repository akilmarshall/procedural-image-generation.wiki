This algorithm directly builds on the ideas from [MCI](https://github.com/akilmarshall/procedural-image-generation/wiki/Minimum-Conformity-Improvement), with the goals of:

* producing "good" images quickly
* maintaining a high rate of improvement over the life of the algorithm, terminating otherwise.

MCI started with random images and attempted to manipulate them into better images. In retrospect begging with a random input is not conducive to the 
algorithms performance, instead of "building" an image it is instead "correcting" the error present in the stochastic start state.

Stochastic Conformity Improvement (SCI) will instead initialize from a sparse image with only a few tiles defined. However, the domain of the [conformity](https://github.com/akilmarshall/procedural-image-generation/wiki/Genetic-Algorithms#conformity-function) function is `$\mathbb{T}$` and not `$\{\mathbb{T}\cup \empty\}$`. So I will extend the definition of the conformity function here,

```math
\mathbb{C}^\prime(t) = 
\begin{cases}
\mathbb{C}(t) &\text{if }t\in\mathbb{T} \\
\empty & \text{otherwise}
\end{cases}.
```

(For convenience `$\mathbb{C}^\prime$` will be referred to as `$\mathbb{C}$` for the rest of this page)

Previously it was a natural notion to force conformity from a tile to it's neighborhood; from that tile's neighbor function simply pick new neighbors from the correct pool. However now that each tile location may or may not be defined it is not so obvious.

When a tile is undefined in `$\{0, 1, 2, 3, 4\}$` of it's neighbor's will be defined, let us examine each case:

### 0 Neighbors defined

Nothing should happen the algorithm has no information and shall not make a purely stochastic action.

### 1 Neighbor defined

Set the tile from a stochastic choice from the defined neighbor.

```python
t = choice(nids(nid, d))
```

1. begin with a sparse input image `$\text{I}\in\mathbb{M}_{n\times m}(\mathbb{T})$`
2. select the tile with minimum conformity or halt (all conforming)
3. force conformity on the tile's neighborhood
4. goto 2.