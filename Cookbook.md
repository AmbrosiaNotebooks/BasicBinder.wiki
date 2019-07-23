# A Cookbook of Ambrosia Models

Here we present a number of models.

## A Simple Model

[`Princess.py`](sips/Princess.py)  
In one class we started with a snowman, but she turned out to be a princess.
This model demonstrates the relationship between the different kinds of transformations (`scale`, `translate`, and `rotate`).  Note that the order of the transformations is important; swapping adjacent transformations
typically changes the effect.  Note, also, that the author has taken ownership of the model
with a copyright statement.

[ [[/images/princess.png|princess.png]] ](images/princess.png)  


[`Snowman.py`](sips/Princess.py)  
This was the culmination of our first experiment with modeling during the first week of class.

Things to note:
* The model includes a comment with author's name.
* There is only one snowman head, but the carrot can be colored differently as you add multiple heads (see code).

[ [[/images/snowman.png|snowman.png]] ](images/snowman.png)  


[`TinkerToy14.py`](sips/TinkerToy14.py)  
This is our friend Mort. He's suffered some serious injury over the years. Here, for example, he has no head:

[ [[/images/tinkertoy14.png|tinkertoy14.png]] ](images/tinkertoy14.png)  


Constrained Solid Geometry (CSG) Models
---  
[`GoStone.py`](sips/GoStone.py)  
This is our experiment to create a Go stone. It makes use of an Intersection to generate a 75x40 object centered at the origin. I've added two: one one and one black. These materials could be greatly improved.

[ [[/images/gostone.png|gostone.png]] ](images/gostone.png)  


[`StoneTrim.py`](sips/StoneTrim.py)  
Our experiment with complex CSG primitives. We construct
a cutting tool (using a Difference) that is used to carve shapes in another solid (here, a cube).

[ [[/images/stonetrim.png|stonetrim.png]] ](images/stonetrim.png)  


Mesh Construction
---
[`Cube1.py`](sips/Cube1.py)  
We constructed a Mesh-based cube from individual faces.

[ [[/images/cube1.png|cube1.png]] ](images/cube1.png)  


[`Cube2.py`](sips/Cube2.py) 
This generates the same model as above, but the cube is extruded by providing the front face and a transformation that takes us to the back face.
* **Add the cube picture later after running the model**.  


[`Cube3.py`](sips/Cube3.py)  
This generates a cube, but the final result is rotated 45 degrees about the y-axis. It uses sweep!

[ [[/images/cube3.png|cube3.png]] ](images/cube3.png)  


[`Planter1.py`](sips/Planter1.py)  
This is a swept redwood planter, with 7 sides. Notice the bottom has a 7-sided drain hole because the profile does not meet the y-axis. Swept objects are always solid.

[ [[/images/planter1.png|planter1.png]] ](images/planter1.png)  

The second model is the same as first, but the number of steps is 30, and not 7, and the profile makes contact with the y axis. This object is solid. We could, if we wanted, extrude a 7 sided drill bit and drill a 7-sided hole in the bottom for drainage.  

[ [[/images/planter2.png|planter2.png]] ](images/planter2.png)  

Below, we see the cross sections of the planter-with-hole (top) and the planter without hole (bottom).

[ [[/images/plantercross.png|plantercross.png]] ](images/plantercross.png)  


[`StarBracelet.py`](sips/StarBracelet.py)  
Here, we construct a swept bracelet with a star as its cross-section. To form the star easily, we construct a decagon, and then scale in every other point. This profile is then offset from the origin, and swept. I've used a cube, rotated as a wedge, colored blue, to act as snips to reveal the profile.

[ [[/images/starbracelet.png|starbracelet.png]] ](images/starbracelet.png)  


[`Cube4.py`](sips/Cube4.py)  
We re-visit the well worn task of constructing a cube. This time we construct it using polygon profile for a Prism. The polygon assures one point of the profile is on the +x axis. The diameter is 100, so we scale it up by the square root of 2 to get edges of length 100. Prisms always have depth 100, are oriented along the z-axis, and contain the origin.

[ [[/images/cube4.png|cube4.png]] ](images/cube4.png)  

Below is an image of a star prism made using the same method.

[ [[/images/starprism.png|starprism.png]] ](images/starprism.png)  


[`Planter4.py`](sips/Planter4.py)  
Here's a perfectly smooth flower pot, with no drain hole. It is the result of constructing a Spindle whose profile is similar to those above.

[ [[/images/planter4.png|planter4.png]] ](images/planter4.png)  