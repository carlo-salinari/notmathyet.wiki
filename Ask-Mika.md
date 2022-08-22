## Meta banana:banana: problem

## Guiding principles

> Gaussian elimination is a polynomial algorithm for the [constraint] language consisting of all linear relations (Dechter p. 307)

> The principle of symbolic algorithms is to combine and then to simplify the constraints

> partial data + inference = solution [?]


## Observations

1. a system of linear equations is a collection of constrains that must be satisfied

    * (actually, since equations typically express collections of constrains, a system can be thought as a collection of sub-collections of constraints)

2. in particular, the collection describes a network of simultaneous constraints over the admissible values (domains) of the unknown variables
3. the constraints come in the form of relations among the unknowns, captured by linear equations
4. the constraints are not explicitly defined on the domain of the unknowns (_extensional constraints_), like:

    * $x_1$ is in $\\{-2, 3\\}$

    but, rather, implicitly (_intensional constraints_ embedded in the equations):

    * explore a forest of rewrites until you find a "better" equation
    * squeeze out all the inferences in order to progressively reduce the domain of the unknowns

5. [side note: are "unknown", "variable" and "parameter" synonyms? not really, explain difference somewhere]
6. the Gaussian elimination is a clever algorithm providing the following benefits:

    * the number of rewriting steps is kept low (possibly optimal?)
    * the rewriting process converges towards defining a _canonical form_ of the system (we trade (delay?) insight in exchange of efficiency by refraining from creating an ad-hoc narration of the solution of the particular system under consideration)
    * the _canonical form_ then gives us explicit information about the solutions of the system

### Setting the stage:  
0 equations, 0 unknowns  
we can only float in numbers with no relations between them

${ 5 }$  
${ 42 }$  

1 equation, 0 unknowns  
by introducing the binary relation `=`
we gain two types of statement:  

identity:  
${ 5 = 5 }$

contradiction:  
${ 5 = 42 }$  

### Trivial example: 1 equation, 1 unknown

a third and fourth statement:  
  
assignment (_extensional constraint_)  
$x_1 := 5$

computation (can we consider computation as a tangle (collection/graph) of _intentional constraints_?)  
$2x_1 ≟ 42$

or maybe we could write\
$2x_1 ::= 42$\
$2x_1 \stackrel{☯}{=}42$\
$2x_1 \stackrel{?}{is} 42$\
$2x_1 {is_?} 42$\
$2x_1 is 42$

`2x is? 42` might imply that we are relying on side effects! Not a pure function.

### Simple example: 2 equations, 2 unknowns

### Less simple example: 3 equations, 3 unknowns

[Switch, Multiply, Add](https://math.stackexchange.com/questions/36010/gauss-elimination-with-constraints) as backtracking, unification, and recursion
