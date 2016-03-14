## Genetic algorithm

Algorithm:

    Randomly initialize population of candidate solutions
    While termination condition is not met:
        Evaluate fitness of all candidates
        # Select parents of next generation
        Rank candidates on fitness
        Select first half
        # Apply genetic operators to create next generation
        For each pair of candidates:
        # Apply crossover
            Pick random crossover point
            Create two children by swapping values among them after that point
        # Apply mutation
            Randomly change values in offspring

Details:
* Approximate fitness function
* Adaptive GA: adapt p(genetic operator) based on population information
* Termination conditions: maximum number of generations reached or fitness threshold reached

Components:
* Random problem generator
* Problem representation
* Genetic algorithm implementation

--------

MAXSAT

Create problems consisting of a number of variables _v_ and clauses _c_.
Clauses contain disjunction of positive/negative literals.
A population consists of a number of individuals having _v_ genes with value 0/1.
Objective function is number of clauses satisfied.

### Resources
* [Selection in genetic algorithms](https://en.wikipedia.org/wiki/Selection_%28genetic_algorithm%29)
* [Fitness proportionate selection](https://en.wikipedia.org/wiki/Fitness_proportionate_selection#Java_-_stochastic_acceptance_O.281.29_version)