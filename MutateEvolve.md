MutateEvolve is a naive genetic algorithm that attempts to optimize a population through a culling and mutation step.

1. Initialize the population randomly
2. for t time steps
3. order the population by fitness
4. cull the bottom half
5. copy the fit half, mutating each at a random position
6. goto 3.

### Analysis

## Variations
How can MutateEvolve be tweaked or modified in order improve its performance (either increase fitness scores, or decrease time required to maximize fitness). 

### MutateImprove

In the mutation step select a random position than select the tile that would maximize fitness as that location, other wise choose randomly.