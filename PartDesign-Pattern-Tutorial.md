# Tutorial: Lattice PartDesign Pattern

[[pdpattern-tutorial.files/pdpattern.png]]

Featuring:

- [[Lattice PartDesign Pattern|Feature PartDesignPattern]]
- [[Attached Placement|Feature AttachedPlacement]]
- [[Array an attached placement ("subsequencing")|Feature AttachedPlacementSubsequence]]

Complexity: intermediate

Requires: FreeCAD v0.17 or later, Lattice2 add-on installed

Finished project file: https://github.com/DeepSOIC/Lattice2/blob/master/ExampleProjects/pdpattern-body-tutorial.FCStd

## Overview

We create an irregular array of latches in a PartDesign Body, with latch modeled as another body.

## Tutorial

1. Model a latch

Let's create a latch optimized for injection molding as a Body. It has a hole in base plate, to simplify the mold.

[[pdpattern-tutorial.files/01-model-a-latch.png]]

Do it however you like. But:
* baseplate (not part of the latch) must be the first feature of the body
* the pocket cutting the hole under the latch should be deep enough for maximum versatility of the latch body.
* do not use fillets, chamfers, thickness, drafts, and native PartDesign Patterns, as these are not supported by Lattice PartDesign Pattern yet.


2. Attach a reference placement

Use Attached Placement to create one:<br>
[[icons-png/Lattice2_AttachablePlacement.png]]<br>
or you can use a plain movable placement aligned by hand or by expressions, it doesn't matter how you create the placement.

Reference placement is like a handle to pick-and-place your latches. The most convenient place for this tutorial is the center of the latch, at its root, right where the edge of the thing to be held by the latch touches it. You can have as many different reference placements as you like, for uses in different situations.

[[pdpattern-tutorial.files/02-attach-ref-plm.png]]

3. Model a body

[[pdpattern-tutorial.files/03-model-a-part.png]]

Use any PartDesign tools, no limitations now. The body must be in the same document as the latch.

4. Create a sketch for making an array of placements

Draw an L shape for each occurrence of the latch. Make sure to draw the L-shapes in a consistent direction and chirality 
(for example, start with line parallel to the latch, in CW direction, and finish with a line setting the direction of latch). 
Use sketcher's Clone/Array tools to your advantage.

 [[pdpattern-tutorial.files/04-sketch-for-placements.png]]

5. Attach a single placement to the first L of the sketch.

Use Attached Placement tool:<br>
[[icons-png/Lattice2_AttachablePlacement.png]]<br>
Attach the placement to the first L-shape of the sketch, the one which has Edge1 and Edge2.

[[pdpattern-tutorial.files/05-attach-placement.png]]

You will likely have to fiddle with attachment offset angles to get the right orientation. Make sure the paper plane is placed so that if you pick the latch with its reference placement and put it where you want, the reference placement would then line up with the placement we are attaching now.

Note: In FreeCAD 1.0 and above, you must select the Attach Placement tool **before** selecting the sketch line otherwise you'll get an error in the next step. See this discussion for details: https://github.com/DeepSOIC/Lattice2/discussions/148

6. Array an attached placement

Boom! Array.

[[pdpattern-tutorial.files/06-subsequencing.png]]

If the array is missing some occurrences, you probably attached the placement at step 5 to non-first L shape. You can just change PlacementSubsequense's 'Cycle Mode' to `Periodic`.
 
7. Lattice PartDesign Pattern

Select latch body, reference placement, and the array in order.
Apply Lattice PartDesign Pattern<br>
[[icons-png/Lattice2_PDPattern.png]]

[[pdpattern-tutorial.files/07-pdpattern.png]]

You should get a broken result...

[[pdpattern-tutorial.files/08-garbage.png]]

The result is broken, because LatticePattern replicates the baseplate of the latch body. This causes self-intersection. You can change LatticePattern's 'Selfintersections' to true to obtain a non-broken result with all the baseplates, but we want to get rid of them. so...

8. change LatticePattern's 'SkipFirstInBody' to `True`

[[pdpattern-tutorial.files/09-skipfirstinbody.png]]

And we are done!

[[pdpattern-tutorial.files/pdpattern.png]]

Notice that we have holes in our part. LatticePattern doesn't fuse up the whole body - it replays every feature of the latch body 

-----------

Lattice Pattern generally has the same restrictions as PartDesign Patterns do. However there are important differences:

* Lattice Pattern can copy other Lattice Pattern (i.e., avoids the need for Multitransform container)
* Lattice Pattern does not support mirroring yet, at all.
* Lattice Pattern can copy PD boolean feature, if it is not in `Common` mode
* Lattice Pattern can copy features from other bodies, and whole bodies worth of features (as shown in this tutorial).

Lattice Pattern has a few more properties that alter its behavior, not mentioned in this tutorial. It allows to invert signs of features, for example.

Reference placements are required when using features from other bodies. Reference placement must be in the same body as the features to copy. Target placements must be in the active body.

To create a placement or array of placements in a Body, you must activate the body beforehand. 
You won't be able to drag a placement/array into a body if it was created in the root. 
You can drag a placement/array across bodies, only if the placement/array was originally created in a body.

You can also copy placements and arrays across body boundaries with PartDesign Shapebinder tool (make sure to copy the whole thing). Placements/arrays are also recognized by Lattice behind Part-o-Magic Ghost. 

