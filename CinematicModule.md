# cinematic module
***

##  module description : 
provide all basic tool to compute the position of an industrial robot in a 3D vector space

## class provided : 
* [[RevoluteJoin|RevoluteJoin]]
* [[LinearJoin|LinearJoin]]
* [[JoinSystem|JoinSystem]]


## code exemple : 

you can create a joinSystem object by importing the class JoinSystem and than create an instence of the class and then adding all the join you need: 
 
`from pathSolver.JoinSystem import *`

`JS = JoinSystem()`

`JS.addJoin(RevoluteJoin(VectorSpaceAxis.X, np.array([0, 1, 0])))`

are you can juste create a instance of Joinsystem and pas a list of all join you need:

`JS = JoinSystem([RevoluteJoin(VectorSpaceAxis.X, np.array([0, 1, 0]))])`

## dependecy :
* numpy
* math