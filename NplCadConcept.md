### Solid modeling(Brep and Csg)
#### Boundary Representation
Boundary representation models are composed of two parts: topology and geometry (surfaces, curves and points).

The main topological items are: faces, edges and vertices.

A face is a bounded portion of a surface; an edge is a bounded piece of a curve and a vertex lies at a point. Other elements are the shell (a set of connected faces), the loop (a circuit of edges bounding a face) and loop-edge links (also known as winged edge links or half-edges) which are used to create the edge circuits. The edges are like the edges of a table, bounding a surface portion.

Compared to the constructive solid geometry (CSG) representation, which uses only primitive objects and Boolean operations to combine them, boundary representation is more flexible and has a much richer operation set. In addition to the Boolean operations, B-rep has extrusion (or sweeping), chamfer, blending, drafting, shelling, tweaking and other operations which make use of these.
#### Constructive Solid Geometry
Constructive solid geometry (CSG) connotes a family of schemes for representing rigid solids as Boolean constructions or combinations of primitives via the regularized set operations discussed above.

CSG and Boundary Representations are currently the most important representation schemes for solids.

CSG representations take the form of ordered binary trees where non-terminal nodes represent either rigid transformations (orientation preserving isometries) or regularized set operations. Terminal nodes are primitive leaves that represent closed regular sets. The semantics of CSG representations is clear. Each subtree represents a set resulting from applying the indicated transformations/regularized set operations on the set represented by the primitive leaves of the subtree.
#### The difference between CSG and Brep
CSG models the part as a tree structure where the leaves are positioned primitive objects and the intermediate nodes are Boolean operations to combine them. Boundary Representation models the ‘skin’, the interface between solid and non-solid.
![image](https://cloud.githubusercontent.com/assets/5885941/25085966/7e77c7b2-2397-11e7-96ea-0b6ded8cfd00.png)
![image](https://user-images.githubusercontent.com/5885941/27904169-5b724f7e-626e-11e7-8d6b-a6fbf85cc15e.png)
![image](https://user-images.githubusercontent.com/5885941/29810787-d10e21ba-8cd3-11e7-94bf-ddfb13b10502.png)
### Foundational Classes
#### Geometry
- Point
- Path
- Curve
- Surface
#### Topo items
- Vertex
- Edge
- Loop
- Face
- Shell
#### Operations
- Boolean
- Extrusion 
- Reflect
- Setsurf
- Tweaking 
- Drafting
- Chamfering
- Blending
- Shelling
- Unfolding
- Giving sheet objects thickness
- Filling
- Giving wire objects thickness
- Lofting
- Patterns
- Customs
#### Euler operations
Containing all possible Euler operators, 99 in all.

- Basic list

| Name   |      Description      |
|----------|:-------------:|
| MBFLV |Make Body-Face-Loop-Vertex|
| MEV |Make Edge-Vertex|
| MEFL |Make Edge-Face-Loop|
| MEKL |Make Edge, Kill Loop|
| KFLEVB |Kill Faces-Loops-Edges-Vertices-Body|
| KFLEVMG |Kill Faces-Loops-Edges-Vertices, Make Genus|
- Full list
![image](https://user-images.githubusercontent.com/5885941/27942565-68239a74-630a-11e7-8c5b-c0244c5abca9.png)
![image](https://user-images.githubusercontent.com/5885941/27942573-8025eaa0-630a-11e7-95fe-660df3f1ddaf.png)

#### Features
![image](https://user-images.githubusercontent.com/5885941/30958179-ebac4076-a46e-11e7-95ff-c34e5b315c39.png)

#### Sketch

#### Constraints
- Point-Point
- Point-Line
- Point-Plane
- Line-Line
- Line-Plane
- Plane-Plane

#### Data structures
- Winged edge
- Half edge
- KD tree
#### Online resources
- [jsketcher](https://github.com/xibyte/jsketcher)
- [oce](https://github.com/tpaviot/oce)
- [modeling data](https://www.opencascade.com/doc/occt-7.1.0/overview/html/technical_overview.html#OCCT_TOVW_SECTION_3)