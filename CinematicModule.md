# cinematic module
***

##  module description : 
provide all basic tool to compute de position of an industrial robot in a 3D vector space

## class provided : 
* RevoluteJoin
* LinearJoin
* JoinSystem

## class description:
###  RevoluteJoin :
the revoluteJoin is use to model a simple rotating join in funtion of an angle in radian.

to create a revoluteJoin object you need to specifie at least the rotation axis and the position of the next join relativly to the revolute joint.

You can specify on which axis you want to the joint to rotate between X,Y,Z by passing :
 
`VectorSpaceAxis.X` for X

`VectorSpaceAxis.Y` for Y

`VectorSpaceAxis.Z` for Z

You also need to specifie the next joint position by passing a numpy array with the coordinate x,y,z of the next joint:

`np.array([x, y, z])`

you can also specifie a limit for the join to do so you only need to pass list containing the minimum and maximum limit:

exemple to specifie a minimum limite of 1  and a maximum limite of 5 you need to pass `[1, 5]`

**exemple :**
 
* create a revoluteJoin rotating on X axis without specifing the limit :
 
`join = RevoluteJoin(VectorSpaceAxis.X, np.array([0, 0, 1]))`
* create a revoluteJoin rotating on Y axis specifing the limit (1,6) : 

`join = RevoluteJoin(VectorSpaceAxis.X, np.array([0, 0, 1]), [1,6])`

### LinearJoin

the LinearJoin is use to model a simple linear join in funtion of an distance in meter.

to create a LinearJoin object you need to specifie at least the translation axis and the position of the next joint relativly to the linear joint.

You can specify on which axis you want the joint to translate between X,Y,Z by passing :
 
`VectorSpaceAxis.X` for X

`VectorSpaceAxis.Y` for Y

`VectorSpaceAxis.Z` for Z

You also need to specifie the next joint position by passing a numpy array with the coordinate x,y,z of the next joint:

`np.array([x, y, z])`

you can also specifie a limit for the joint to do so you only need to pass list containing the minimum and maximum limit:

exemple to specifie a minimum limite of 1  and a maximum limite of 5 you need to pass `[1, 5]`

**exemple :**
 
* create a LinearJoin translating on X axis without specifing the limit :
 
`join = LinearJoin(VectorSpaceAxis.X, np.array([0, 1, 0]))`
* create a LinearJoin translating on Y axis specifing the limit (1,6) : 

`join = LinearJoin(VectorSpaceAxis.Y, np.array([0, 0, 1]), [1, 6])` 

## code exemple : 

you can create a joinSystem object by importing the class JoinSystem and than create an instence of the class and then adding all the join you need: 
 
`from pathSolver.JoinSystem import *`

`JS = JoinSystem()`

`JS.addJoin(RevoluteJoin(VectorSpaceAxis.X, np.array([0, 1, 0])))`

are you can juste create a instance of Joinsystem and pas a list of all join you need:

`JS = JoinSystem([RevoluteJoin(VectorSpaceAxis.X, np.array([0, 1, 0]))])`

## dependecy
* numpy
* math