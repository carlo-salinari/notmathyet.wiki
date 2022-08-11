# Meta banana problem :banana:

### Observations

1. linear equations systems represent a network of constraints over the value of unknown variables
2. the constraints come in the form of relations among the unknowns, captured by linear equations
3. the constraints are not explicitly defined on the domain of the unknown, like:

    * $x_1$ must be either $-2$ or $+3$

    but, rather, implicitly:

    * explore a forest of rewrites until you find a "better" equation
    * squeeze out all the inferences in order to progressively reduce the domain of the unknowns

5. [side note: are "unknown", "variable" and "parameter" synonyms?]