`$\mathbb{I}$` denotes a tiled image, that is an image composed of a **tile sheet**
also known as a **tile set**.

<p align="center">
<img src=https://imgur.com/suCdR2N.png alt="A tile sheet generates an image" width="500" align="middle"/>
</p>
<p align = "center">The tile set "generates" the image</p>

`$\mathbb{T}$` denotes the tile sheet of `$\mathbb{I}$`,

```math
\mathbb{T} = \{t_1, t_2, \cdots{}, t_n\}
```
each tile set `$\mathbb{T}$` contains `$n$` items each denoted `$t_i$` where
`$1\leq i \leq n$`.

### Neighbor Function

Each image `$\mathbb{I}$` also has an associated **neighbor** function,

```math
    \mathcal{N}_{\mathbb{I}}::t\to d\to \left[t\right],
```

<p align="center">
<img src=https://imgur.com/8reI0hs.png width="300"/>
</p>
<p align = "center">Example of the neighbor function</p>

that takes a tile and a direction and returns a list of the tiles seen adjacent
in the specified direction `$\mathbb{D}=\{0, 1, 2, 3\}$`.

<p align="center">
<img src=https://imgur.com/9MSJKR7.png  width="200"/>
</p>
<p align = "center">Neighbor directions</p>

### Tiled Image Statistics 

Together `$(\mathbb{I}, \mathbb{T}, \mathcal{N})$` can be called
**tiled image statistics** (TIS).
