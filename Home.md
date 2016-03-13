### Genetic algorithm

Algorithm:
    Represent population of candidate solutions as array of values
    While termination condition is not met:
    Apply fitness evaluation
    Take certain proportion of fittest individuals
    Apply genetic operators to create next generation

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