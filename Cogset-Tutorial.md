# Tutorial: bicycle cogset

[[cogset-tutorial.files/finished-project.png]]

Tools covered:

- Polar array
- Linear array
- Populate with copies
- Populate with children
- ParaSeries

Complexity: intermediate

Requires: FreeCAD v0.17 or later, Lattice2 add-on installed

## Overview.

First we model a single parametric sprocket. Then we generate all sprockets with paraseries, and space them apart.

## Tutorial

1. Create a spreadsheet. Add some values to control the sprocket we are about to construct.

Assign an alias to the cell that holds the number of teeth: &#39;&#39;&#39;n\_teeth&#39;&#39;&#39;.

[[cogset-tutorial.files/01 spreadsheet.png]]

It is recommended to keep teeth count low here.


2. Create a Lattice Polar Array
 [[icons-png/Lattice2_PolarArray_New.png]]

Set &#39;Count&#39; property to match spreadsheet&#39;s n\_teeth, by making an expression &quot;Spreadsheet.n\_teeth&quot;

Increase &#39;Radius&#39; to a comfortable value, say 25 mm. The actual value doesn&#39;t matter.

 [[cogset-tutorial.files/02 polar array.png]]

3. Create a sketch on XY plane, and draw out one segment of the sprocket.

\* use edges of the array as external references to your advantage. But take care to use first and second planes (Edge1 and Edge8), as they are stable with respect to changing number of teeth.

\* try to make the sketch robust, and fully constrained. The sketch will vary in automated manner later on, so it&#39;s important.

[[cogset-tutorial.files/03 tooth profile.png]]

Note how in this sketch, I used solver to figure out the gear radius from angle between teeth and chain pitch. You can of course use math for the radius instead…

The blue circles represent chain rollers. Green outline is the tooth. Even though I used a lot of &quot;bad&quot; constraints that are prone to flipping, the sketch seems to be robust enough.

4. Select the sketch, the array, and apply Lattice2 &quot;Populate with copies: build array&quot;
 [[icons-png/Lattice2_PopulateCopies_Array.png]]

You should see a gear. However, the gear is not connected yet, so we can&#39;t extrude it into a solid. To verify, select it, and invoke Lattice2 Inspect.

 [[icons-png/Lattice2_Inspect.png]]

 [[cogset-tutorial.files/04 populate.png]]

We want a single wire of the whole gear.

5. Connect up the wire: select the Populate object, and apply Part Connect. You should get a compound containing a single wire now.

[[cogset-tutorial.files/05 connect.png]]

6. Part Extrude Connect object, symmetric, by 2.4 mm

7. Save project!

While saving at this point isn&#39;t necessary, Paraseries tool (which we are about to use) is known to crash FreeCAD quite easily.

8. Select Extrude, and invoke ParaSeries
 [[icons-png/Lattice2_ParaSeries.png]]

An error message will pop up, telling you that the new Paraseries object is disabled. That&#39;s OK, click Continue.

9. Set up Paraseries object:

- in &#39;ParameterRef&#39; property, type in &#39;&#39;&#39;Spreadsheet.n\_teeth&#39;&#39;&#39;. That&#39;s the value on our project that we want to vary.

- in Values property, click the &quot;…&quot; button. And enter list of values, one value on a line. This is the list of teeth count for each sprocket of the cogset.

 [[cogset-tutorial.files/07 paraseries values.png]]

- set &#39;Recomputing&#39; property to Enabled. Hit Enter, and you should see all your gears overlaid in one place.

 [[cogset-tutorial.files/08 paraseries result.png]]

Now, if you are familiar with Lattice &quot;Explode Compound&quot; tool, it might be tempting to explode Paraseries, and move the gears apart manually. But let&#39;s do it in a more parametric way, keeping it all compounded.

10. Make sure mothing is selected, and make &quot;Linear Array: n \* Step&quot;
 [[icons-png/Lattice2_LinearArray_New.png]]

Set it up:

- &#39;Dir&#39; = -Z (0, 0, -1)

- &#39;Count&#39; = 25 (doesn&#39;t matter how much exactly, but no fewer than the number of sprockets in the cogset.

- &#39;Step&#39; = 5 (this sets cog spacing in mm)

11. Select Paraseries, LinearArray, and invoke Lattice2 &quot;Populate with children: build array&quot;.
 [[icons-png/Lattice2_PopulateChildren_Array.png]]

A warning will pop up,  that tries to tell you that we have more placements than cogs. That’s intentional, click Continue.

[[cogset-tutorial.files/finished-project.png]]

Done!

This cogset is of course unfinished. You can add more to it to make it into a usable cogset; the purpose of this tutorial was to show how Lattice2 can help with construction of such things with repeating but different elements.

ParaSeries can work with PartDesign Body, which is especially useful if you want to add some features to sprockets later (for example, sharpening the teeth to make chain engagement more reliable).

In FC v0.16, it used to be possible to fuse wires together with Part Union. However, Part Union in 0.16 wouldn&#39;t accept a compound as the source of shapes, so Lattice workbench has a tool to fuse a compound. In v0.17, Part Union does accept compounds, but it can&#39;t connect wires anymore. That&#39;s why I said to use Part Connect.