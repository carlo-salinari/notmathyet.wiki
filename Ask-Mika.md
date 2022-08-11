# Meta banana :banana: problem

## Observations

1. linear equations systems represent a network of simultaneous constraints over the value of unknown variables
2. the constraints come in the form of relations among the unknowns, captured by linear equations
3. the constraints are not explicitly defined on the domain of the unknown, like:

    * $x_1$ is in $\\{-2, 3\\}$

    but, rather, implicitly:

    * explore a forest of rewrites until you find a "better" equation
    * squeeze out all the inferences in order to progressively reduce the domain of the unknowns

4. [side note: are "unknown", "variable" and "parameter" synonyms?]
5. the Gaussian elimination is a clever algorithm guaranteeing that:

    * the number of rewriting steps is kept low (possibly optimal? I dunno)
    * the rewriting process converges towards defining an explicit solution set (or establishes that there are none)
    * very little insight is gathered about what's going on (numerical scum!)
   

### Trivial example: 1 equation, 1 unknown

### Simple example: 2 equations, 2 unknowns

### Less simple example: 3 equations, 3 unknowns


