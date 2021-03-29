# JoinSystem 

***

## Description:

JoinSystem is a class use to model a colection of join of all type( Revolute, Linear ...) The class provide usefull function to compute the position of the last join of the system and to calculate the gradiant of each join on the position of the last join. 

## create a JoinSystem :

You can create a JoinSystem without any argument, and in this case your JoinSystem will not contain any join :

`JS = JoinSystem()`

are you can create a JoinSystem by providing him a list of Join : 

`listJoin = [RevoluteJoin(VectorSpaceAxis.X, np.array([0, 1, 0]))]`

`JS = JoinSystem(listJoin)`

## adding join to the system : 

you can add join to the system using the `addJoin` methode and specifing the Join you want to add :

`newJoin = LinearJoin(VectorSpaceAxis.X, np.array([0, 1, 0]))`

`JS.addJoin(newJoin)`

## computing position of the last Join : 

to compute the position of the last Join after creating your system you only need to use the function `getLastJoinPosition(q) ` where q is a list of all join state for exemple if we want to compute the position of a JoinSystem with 3 join where state of join1 is 3, state of join2 is 6 and of join3 is 0.1 we only need to do : 

`position = JS.getLastJoinPosition([3,6,0.1])`

## computing position and orientation of the last Join :

to compute the position and orientation of the last Join you need to provide the same argument as if you were using the `getLastJoinPosition(q) ` but to the function `getLastJoinPositionAndOrientation(q)` the only difference between the to function is that `getLastJoinPositionAndOrientation(q)` will return you an array (12,1) numpy array were the 3 first line represent the position of the lastJoin and the the 9 other line represente the orientation of the join in the form of a rotation matrix. 

`pose = JS.getLastJoinPosition([3,6,0.1])`

