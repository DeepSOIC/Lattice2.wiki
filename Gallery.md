This is a gallery of screenshots of models made with help of Lattice workbench. They are here to highlight some capabilities of the workbench.

## Geodesic-dome array
![](gallery/geodesic-array.png)

Array built on vertices of a geodesic dome (from [Pyramids and Polyhedronms add-on](https://github.com/eddyverl/FreeCAD-Pyramids-and-Polyhedrons))

Features used:

* [[Downgrade|Feature Downgrade]] to obtain the vertices
* [[Attached Placement|Feature-AttachedPlacement]]
* [[Array an attached Placement|Feature AttachedPlacementSubsequence]]
* [[Multi cut|Feature MultiCut]] to cut the holes in the frame

## Pi tower
![Pi tower](gallery/pi%20tower.png)

Lattice can use array of placements to arrange sets of strings. 

Features used:

* [[Linear Array|Feature LinearArray]], [[Polar Array|Feature PolarArray]] and [[Populate With Children|Feature PopulateChildren]] to generate a helical array of placements
* [[Shape String|Feature ShapeString]] to generate the letters and populate them to the array.

## Circular hole pattern
![Circular hole pattern](gallery/paraseries-expression.png)
This kind of arrangement is common to be found on various grilles.

Features used:

* [[Polar Array|Feature PolarArray]] as a template for ParaSeries. Expression is used to tie radius to number of elements.
* [[ParaSeries|Feature ParaSeries]] for generating a set of circular arrays by varying parameters of the single polar array feature.

## Exploding: enumerating faces
![explode](gallery/bad-compsolid-exploded-faces.png)
This was used to demonstrate an unsuccessful creation of a CompSolid in FreeCAD.

Features used:

* [[Downgrade|Feature Downgrade]] for converint a shape into a set of unbound faces (compound).
* [[Linear Array|Feature LinearArray]] to define explosion pattern
* [[Populate With Children|Feature PopulateChildren]] to move the faces apart
* [[Populate With Copies|Feature PopulateCopies]] to generate the matching pattern of transparent whole objects, to assist identifying the faces.

Tutorial:

1. Lattice Downgrade your object to faces.
2. Create Linear array of placements 
3. Increase the 'Count' property if the array to match or exceed the number of faces.
4. Adjust 'Step' property of the array to value large enough to avoid overlapping.
5. Populate with children (select first the downgrade, then the array).
6. Populate the array with copies of the whole shape.
7. for the last Populate, change 'draw mode' to `shaded`, and transparency to something high.

## Bounding boxes
![bounding-boxes](gallery/boundboxes.png)
Bounding boxes are useful to get robust links for attaching sketches. Note that even though they are displayed in wireframe mode by default, they are solids.

Features used:

* [[Downgrade|Feature Downgrade]] for splitting object into faces
* [[Bounding Box|Feature BoundBox]] for generating bounding boxes


## Analysis tools
![](gallery/involute-probing.png)
![](gallery/sublink-feature.png)
There is a tool for quick info on compounding structure of objects (Lattice uses compounds heavily, but the structure is not exposed by FreeCAD, so this tool is provided). There is another tool for reading off various parameters of shapes. The tool creates a document object listing these parameters, so that they can be used in expressions.


## More...

[](gallery/worm-cutter-done.png)
![](gallery/christmas-tree%20v3.png)
![](gallery/lattice-openwires.png)
![](gallery/skyscraper generator.png)
![](gallery/placement_interpolator_fixed.png)

