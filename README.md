# OpenRadial-7

A detailed 3D CAD model of a seven-cylinder radial engine, built in Autodesk AutoCAD as a mechanical design and learning project for Hack Club.

**Status: Work in progress**
<img width="657" height="566" alt="WhatsApp Image 2026-12-16 at 12 10 23 AM" src="https://github.com/user-attachments/assets/4fcffe43-7be3-448d-9ba0-5e5f193d5163" />


## About the project

OpenRadial-7 explores how a radial engine fits together internally. Instead of modelling only the exterior, I wanted to build the individual mechanical components, understand their purpose and assemble them into a single model.

The engine uses seven cylinders arranged around a central crankshaft, with one master connecting rod and six articulating rods. The model also includes air-cooled cylinders and a developing overhead valve mechanism. A cutaway version exposes internal parts that would otherwise be hidden.

## Current features

- Crankshaft with offset crankpin
- Master connecting rod and six articulating rods
- Seven hollow pistons with ring details and wrist pins
- Seven cylinders with cooling fins
- Cutaway cylinder for viewing internal components
- First cylinder head with intake and exhaust valves
- Helical valve springs and spring retainers
- Rocker arms, pivot supports and pins
- Two pushrods for the first cylinder
- Separate layers for mechanical components

## Development screenshots

### Crankshaft and master rod — interference testing

<img width="1919" height="1079" alt="interference-check" src="https://github.com/user-attachments/assets/5c54833f-e9a5-444c-a539-d945c61f7da4" />


This screenshot shows an early interference test while developing the crankshaft and master rod. The red regions indicate overlapping geometry detected during development, not a final clearance result.

### Cylinder head development

<img width="366" height="500" alt="cylinder-head" src="https://github.com/user-attachments/assets/3dd98230-950c-454a-a09a-a94fee847032" />

An early stage of the cylinder head, showing the circular geometry and one of the valve openings.

## How it works

In a radial engine, the pistons are arranged around a common crankshaft. The master rod connects directly to the crankpin, while the six articulating rods connect to the master rod through individual pivot points. This arrangement allows the pistons to transfer their motion to the crankshaft.

The planned valve train uses a cam ring, tappets, pushrods and rocker arms to operate the intake and exhaust valves. The cam mechanism is not yet complete in this model.

## How to open and inspect the model

1. Download the AutoCAD DWG drawing from the repository once it is uploaded.
2. Open it in AutoCAD or a compatible DWG viewer with 3D support.
3. Switch to an isometric view and use the Conceptual visual style.
4. Open Layer Properties to show or hide individual mechanical components.
5. Use 3DORBIT to inspect the assembly from different angles.
6. If using AutoCAD, use INTERFERE to inspect overlapping solids.

The model is intended to be inspected digitally. No physical manufacturing process or validated print tolerances are provided yet.

## Assembly order

The following is the intended CAD assembly sequence, not a verified physical assembly procedure:

1. Assemble the crankshaft and position the master rod around the crankpin.
2. Position the six articulating rods and their pivot pins.
3. Attach the pistons to the connecting rods using wrist pins.
4. Position the piston rings and align the seven cylinders with their respective pistons.
5. Install the cylinder head, valves, springs and retainers.
6. Position the rocker arms, supports, pivot pins and pushrods.
7. Once developed, add the tappets, cam ring, remaining valve assemblies and crankcase.

Keep independently moving components as separate solids. Check their alignment and clearances after each stage.

## Tools and modelling techniques

- Autodesk AutoCAD 2027
- 3D solid modelling and Boolean operations (UNION and SUBTRACT)
- UCS transformations and coordinate-based positioning
- COPY and ROTATE for repeated radial components
- HELIX for valve spring geometry
- MASSPROP for inspecting solid properties
- INTERFERE for static collision checks
- Lapse for recording development sessions

## Challenges and lessons learned

One of the biggest challenges has been positioning repeated components accurately in three dimensions. Incorrect rotation centres and coordinate offsets caused parts to appear in unexpected positions. I also encountered interference between wrist pins and cylinder walls, which was resolved by moving the pins by 2 mm along the Z-axis.

Working with separate layers has made the assembly much easier to manage. Checking for interference throughout development has also helped catch mistakes before adding more components.

## Roadmap

- [x] Crankshaft and connecting rod assembly
- [x] Pistons, rings and wrist pins
- [x] Cylinders and cooling fins
- [x] Initial cutaway cylinder
- [x] First cylinder head and valve mechanism
- [x] First pair of rocker assemblies and pushrods
- [ ] Tappets and tappet guides
- [ ] Cam ring and housing
- [ ] Remaining cylinder head and valve assemblies
- [ ] Crankcase and mounting details
- [ ] Propeller and output shaft details
- [ ] Dynamic clearance checks and motion demonstration

## Limitations

This is an educational CAD project, not a validated combustion engine design. Static interference checks have been performed at various stages, but full-cycle motion, valve timing, lubrication, thermal behaviour, structural strength and manufacturability have not been validated.

## Development journal

Development progress is recorded through journal entries and Lapse timelapses as part of my Hack Club project. The engine is still being developed, and I plan to update the repository as more components are completed.
