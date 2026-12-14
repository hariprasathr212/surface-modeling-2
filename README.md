# Surface Modelling of a Circular Dish with Central Cone Boss in CATIA (3DEXPERIENCE) – Generative Shape Design

## Aim
To model a circular dish-shaped component with a vertical outer wall, a rim at the top, a conical raised centre and a central hole using the **Generative Shape Design** app of 3DEXPERIENCE CATIA. The surface is created by sketching a half cross-section profile and revolving it about the vertical axis with the surface tools.

## Procedure
1. Log in to the 3DEXPERIENCE platform, select the collaborative space and open the **Generative Shape Design** app. A new **3D Shape** is created with the xy, yz and zx planes and a geometrical set.
2. Select a plane that passes through the vertical axis (the **yz plane** or **zx plane**) and open the **Sketch** tool.
3. Draw the half cross-section profile of the component as an open wire profile. It consists of:
   - The vertical outer wall
   - The bottom (base) of the dish
   - The sloping conical portion rising towards the centre
   - The small raised collar around the central hole
4. Draw a **centre line (axis)** along the vertical axis of the part, to be used as the axis of revolution.
5. Apply **constraints and dimensions** to fix the outer diameter, wall height, cone angle and collar diameter. The sketch should be fully constrained. Exit the sketch.
6. Use **Revolve** (Surface) with the sketch as the profile and the centre line as the axis. Set the angle to 360° to generate the revolved surface.
7. Use **Fillet** (or Shape Fillet) at the corners between the wall, base and cone to remove sharp edges.
8. Use **Extrude** or **Offset** to create the rim surface at the top if it is required as a separate feature.
9. Use **Join** to combine all the surfaces into a single continuous surface.
10. Use **Thick Surface** to give the wall thickness, or **Close Surface** to convert the surface into a solid, if a solid body is required.
11. **Update** the model, check it in shaded and wireframe modes using the View tools, and **Save** the part.

## Result
The dish-shaped component was modelled using surface modelling in Generative Shape Design. The specification tree shows the 3D Shape with its reference planes and geometrical content. The 3D view shows a circular dish with a straight outer wall and a flat rim at the top. Inside, the base rises in a smooth conical slope to a raised collar at the centre, which has a central circular hole. The sketch profile is still visible on the model, showing that the surface was produced by revolving a single cross-section through 360° about the central axis.

https://drive.google.com/file/d/1xpg1EhFy-XbvKN4tFPseQya8p6LxQ8bF/view?usp=drive_link

<img width="1912" height="1072" alt="Screenshot 2026-12-10 112646" src="https://github.com/user-attachments/assets/97240fd3-304a-4df8-a362-a0da6175a49a" />
