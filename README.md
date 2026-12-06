# EX-No.6.1. DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE

## DATE:30.11.2026 

## AIM: 
To Design the various parts of a mechanical component and assemble it using a bottom-up approach then convert it into the orthographic view

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 4 GB of RAM (integrated graphics recommend 6 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## COMMANDS USED:
### Align: 
The Align tool allows you to align, distribute or organize selected elements, annotations, tags and text along the axis you specify. Furthermore, the Arrange feature will automatically neatly place your tags around the current view.
The Align plug-in for Autodesk® Revit® can help to save time while producing complex drawings with large sets of annotation.
Just select a few elements and the Align tool will sort them for you.

### Derive:
Insert design elements such as Components, Bodies, Sketches, Work geometry, Flat patterns or parameters from another design.
The inserted elements update with changes to the original design

### Move: Moves the selected face, body, sketch, or construction geometry a specified distance or angle.
Select the objects to modify then specify the distance or angle. Use set pivot to reposition the manipulator

## PROCEDURE:
Part 1: Make the Base Plate
1. Start a sketch: Open a new design, create a New Component (good practice for assemblies), and start a 2D sketch on the top/ground plane.
2. Draw the outer shape: Sketch a multi-sided / chamfered polygon base plate (similar to an octagon with a cutout notch on one side). Add dimensions and constraints so it is fully defined.
3. Extrude the base: Finish the sketch and use Extrude to give the plate thickness.
4. Add holes and slots: Create a sketch on the top face of the plate to add mounting/pivot holes and the slot/cutout shown in the middle-top images, then Extrude (Cut) through the plate.
<img width="687" height="557" alt="image" src="https://github.com/user-attachments/assets/e7e09480-038d-473c-bef8-f41b084abd4b" />

<img width="900" height="602" alt="image" src="https://github.com/user-attachments/assets/a0c4760b-fbeb-41d4-8dd1-2927397593c3" />

Part 2: Make the Ratchet / Gear Lever
1. Sketch the lever and circular head: On a sketch plane, draw a long lever arm connected to a circular head.
2. Draw one tooth profile: Zoom in on the edge of the circle and sketch a single tooth shape (using lines, arcs, and dimensions as shown in the zoomed-in tooth sketch).
3. Repeat the teeth around the circle: Use Circular Pattern in the sketch (or extrude one tooth first and use Create > Pattern > Circular Pattern on the solid feature) to copy the tooth evenly around the circular head.
4. Extrude the lever: Extrude the lever arm and toothed head to the desired thickness, and add a center hole/boss if needed.
<img width="432" height="698" alt="image" src="https://github.com/user-attachments/assets/6d9ff5ab-5ab2-48fe-9003-0456ffb1aba6" />

Part 3: Make the Linkages and Handles
1. reate the connecting arms/links: Sketch elongated bar/link profiles with rounded ends and holes at the pivot points, then Extrude them.
2. Create the main handles: Sketch the angled/contoured handle shapes (notice how one handle has a neck/bend and grip section, and a matching/complementary handle forms the other side) and Extrude them to thickness.
3. Add pins/fasteners: Model simple cylindrical pins or bolts (or use joint origins) for the pivot points.
<img width="411" height="550" alt="image" src="https://github.com/user-attachments/assets/475e3c68-6024-4586-b232-818bae3281fc" />

<img width="582" height="752" alt="image" src="https://github.com/user-attachments/assets/e098b31a-91a0-4b29-aff9-3b32ba47122a" />

Part 4: Assemble and Add Motion
1. Organize as components: Make sure each major moving part (base plate, ratchet lever, links, left handle, right handle) is its own Component so they can move independently.
2. Position parts: Use Move/Copy (or align faces) to bring the parts close to their working positions without overlapping awkwardly.
3. Apply Joints: Go to Assemble > Joint and use:
   i)Revolute joints for hinge pins and rotating pivots.
   ii)Slider or Planar / Pin-Slot motion if a pin rides inside a slot.
4. Test the movement: Drag the handles or ratchet lever to check that the mechanism pivots smoothly and doesn't collide unexpectedly.

## INPUT: 

#### LINKAGE
![image](https://user-images.githubusercontent.com/113594316/199413513-8fa5b9db-0546-49d0-ad4c-230b22984d3c.png)

#### BASE PLATE  
![image](https://user-images.githubusercontent.com/113594316/199413545-3b2fd515-6e27-4d28-9da3-c9ce20cb2a42.png)

#### GEAR LINKAGE
![image](https://user-images.githubusercontent.com/113594316/199413566-05708531-fc78-44c9-ab98-4f8a9066d318.png)

#### FINGER
![image](https://user-images.githubusercontent.com/113594316/199413594-5de9578e-5800-4e69-8c76-6a5749e31805.png)

#### ASSEMBLED VIEW
![image](https://user-images.githubusercontent.com/113594316/199413636-df0a61ce-964f-490d-9a16-e5986ebbf403.png)

## OUTPUT:
<img width="946" height="671" alt="image" src="https://github.com/user-attachments/assets/efd24ccd-74f8-4a8a-8c49-3718248b7721" />

## RESULT:
Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done
