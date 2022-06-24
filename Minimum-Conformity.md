I propose a procedure to move between an input image and an improved image "quickly".

1. begin with an input image `$\text{I}\in\mathbb{M}_{n\times m}(\mathbb{T})$`
2. select the tile with minimum conformity or halt (all conforming)
3. force conformity on the tile's neighborhood
4. goto 2.

See [here](https://github.com/akilmarshall/procedural-image-generation/wiki/Genetic-Algorithms#conformity-function) for a description of the conformity function.

Ideally this algorithm will improve an image into "finished" quality or provide useful input into another algorithm.

<p align="center">
<img src=https://imgur.com/hklhunQ.png/>
</p>
<p align = "center">5x5</p>