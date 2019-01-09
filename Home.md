//class of algorithms:

before we will start the autumatic game iI will explian what we did untill now.
we build the manualy game with the code the Boaz sent us and with that we built the packmans ghosts and out player.

the manuly game we used the function of azimuth_elevation_dist and rotatae that belong to Boaz in order that the system of Boaz will work with our player.beside that we used the function of Boaz-map.image2frame(map.world2frame).. in order to convert from coordinate to pixel that located the items.



//part 1:
in the automtic game we create EX4Algo.java. we want to build function that will 
get arraylist of boxes and return arraylist of points of latlonalt(we will build function in this class that return arraylist of boxes that boaz built).
we will bulild nodes of latlongalt of every retangle and we will cheak if the nodes in one of the retangle in the game.after that we will collect all the nodes
to new of arraylist of nodes of altlongalt.





//part 2:
in the second part we will create new function of Edges.  
we will create lines(edges)between nodes of box,fruits and etc.

and we will cheak if part of the lines inside the retangle.
if that inside the retangle do not build edges.
in order to do that we planing to build function that  divide the line into parts of points in the line and with the function that beling to Boaz that calles isnodeBox
we will cheak all the points of the line that if they in the specific of retangle-if they do,do not build edges.and if not build edge.



//part 3:
in this part we will use part 1 and 2.
in the next part we will build function that call path- this function will caliculate the nearest fruit that near to our part and throw along with the edges.
in first we will take the list of points that belongs to the retcagle(nodes)
that are not inside the retangle-see part 1.
and we will take the list of fruit to-in order that will add to graph the list of fruits and nodes.after that we will add them to the graph class that belong to boaz(the lists) after that we will cheak(we will use part 2-function)if we can build edge between every two points(fruit and etc).

in the end we will cheak the nearest fruit with the algorithem that belong to boaz.
after that we will build path that connect the fruit to all of the edges of the boxes that are avalible and to the packman if this posible.
in the end our packman will run on this path.

//part 4:
class of  the gui with the only last function of the autumatic game:
we will build the path to the fruit and use the function of rotate that belong to Boaz and while the game do not over or the fruit do not over the game will run throw the pathes.in part 4 we will not add diagrem because its only will be complicated.


the diagrems:
//1
look only the box of EX4Algo:
![EX4Algo](https://github.com/shaikaikov/EX3-4/blob/master/uml/Algorithms.jpg)

part one represnt the first function-CalcNode.
second part represnt the calcedges function.
the thirth part represnt the function path.

the fruitExit function and modifiedPoint function are only addition and dont need to explain on them.

the isNodeinBox and CakcGeoBox and GetLIne are funtion that we built after the planning, isnodebox cheak point of they are in box.CalcGeoBox return list of boxes.
and Getline-we mention that a lot on the parts reprents function the divide the line into a lot of points and return this line.









