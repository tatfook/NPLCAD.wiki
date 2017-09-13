## Boundary Representation
Boundary representation models are composed of two parts: topology and geometry (surfaces, curves and points).

The main topological items are: faces, edges and vertices. 

A face is a bounded portion of a surface; an edge is a bounded piece of a curve and a vertex lies at a point. Other elements are the shell (a set of connected faces), the loop (a circuit of edges bounding a face) and loop-edge links (also known as winged edge links or half-edges) which are used to create the edge circuits. The edges are like the edges of a table, bounding a surface portion. 

Compared to the constructive solid geometry (CSG) representation, which uses only primitive objects and Boolean operations to combine them, boundary representation is more flexible and has a much richer operation set. In addition to the Boolean operations, B-rep has extrusion (or sweeping), chamfer, blending, drafting, shelling, tweaking and other operations which make use of these.
## Constructive Solid Geometry
Constructive solid geometry (CSG) connotes a family of schemes for representing rigid solids as Boolean constructions or combinations of primitives via the regularized set operations discussed above. 

_**CSG and Boundary Representations are currently the most important representation schemes for solids.**_

CSG representations take the form of ordered binary trees where non-terminal nodes represent either rigid transformations (orientation preserving isometries) or regularized set operations. Terminal nodes are primitive leaves that represent closed regular sets. The semantics of CSG representations is clear. Each subtree represents a set resulting from applying the indicated transformations/regularized set operations on the set represented by the primitive leaves of the subtree. 

### The difference between CSG and Brep
CSG models the part as a tree structure where the leaves are positioned primitive objects and the intermediate nodes are Boolean operations to combine them. 
Boundary Representation models the ‘skin’, the interface between solid and non-solid.
![image](https://cloud.githubusercontent.com/assets/5885941/25085966/7e77c7b2-2397-11e7-96ea-0b6ded8cfd00.png)
![image](https://user-images.githubusercontent.com/5885941/27904169-5b724f7e-626e-11e7-8d6b-a6fbf85cc15e.png)
![image](https://user-images.githubusercontent.com/5885941/29810787-d10e21ba-8cd3-11e7-94bf-ddfb13b10502.png)

### Basic Knowledge
- [Solid modeling](https://en.wikipedia.org/wiki/Solid_modeling) is a consistent set of principles for mathematical and computer modeling of three-dimensional solids
- [Boundary representation](https://en.wikipedia.org/wiki/Boundary_representation) **_The history of B-rep and CAD_**
- [Boundary representation](http://www.cgeo.ulg.ac.be/CAO/CAD_07.pdf) A pdf of Solid models and B-rep
- [Topology](https://en.wikipedia.org/wiki/Topology) The introduction of Topology
- [Euler operation](https://en.wikipedia.org/wiki/Euler_operator) The Euler operators modify the graph of connections to add or remove details of a mesh while preserving its topology.
- [Euler operation](https://www.cs.mtu.edu/~shene/COURSES/cs3621/NOTES/model/euler-op.html) The Euler operators implementation
- [Euler operation](http://www.cs.utah.edu/~xchen/euler-doc) The Euler operators implementation
- [Euler operation](http://doc.cgal.org/latest/BGL/group__PkgBGLEulerOperations.html) The Euler operators in cgal/boost
- [Constructive solid geometry](https://en.wikipedia.org/wiki/Constructive_solid_geometry) In 3D computer graphics and CAD CSG is often used in procedural modeling
- [NURBS](https://en.wikipedia.org/wiki/Non-uniform_rational_B-spline)
- [half-edge data structure](https://en.wikipedia.org/wiki/Doubly_connected_edge_list)
### Open Source Library
- [Open Cascade Wiki](https://en.wikipedia.org/wiki/Open_Cascade_Technology) 
- [Open Cascade Source](https://www.opencascade.com/content/latest-release)
- [Cgal](http://www.cgal.org/)
- [CGAL and the Boost Graph Library](http://doc.cgal.org/latest/BGL/group__PkgBGL.html)
- [Parametric 2D and 3D modeler written in pure javascript](https://github.com/xibyte/jsketcher)
- [OpenSCAD + JavaScript](https://github.com/Spiritdude/OpenJSCAD.org)
- [Csg on meshes using BSP trees in JavaScrip](https://github.com/evanw/csg.js)
- [Verb NURBS](https://github.com/pboyer/verb)
### Related Projects
- [Onshape Standard Library](https://cad.onshape.com/FsDoc/library.html)
- [OpenSCAD](http://www.openscad.org/about.html)
- [FreeCAD Feature List](https://www.freecadweb.org/wiki/Feature_list) 
- [FreeCAD User Hub](https://www.freecadweb.org/wiki/User_hub)
- [FreeCAD Part Module](https://www.freecadweb.org/wiki/Part_Module) 
- [FreeCAD PartDesign Module](https://www.freecadweb.org/wiki/PartDesign_Workbench) 
- [FreeCAD Sketcher Module](https://www.freecadweb.org/wiki/Sketcher_Workbench)
- [ACIS](https://en.wikipedia.org/wiki/ACIS) is a geometric modeling kernel developed by Spatial Corporation (formerly Spatial Technology)
### Books
- **[Boundary Representation Modelling Techniques 2006th Edition]** on [Amazon](https://www.amazon.com/Boundary-Representation-Modelling-Techniques-Stroud/dp/1846283124/ref=sr_1_1?ie=UTF8&qid=1491547664&sr=8-1&keywords=Boundary+Representation) or [PDF](http://vdisk.weibo.com/s/uF2XFZ2G5rD1R)
- **[Solid Modelling and CAD Systems: How to Survive a CAD System 2011th Edition]** on [Amazon](https://www.amazon.com/Solid-Modelling-CAD-Systems-Survive/dp/0857292587/ref=mt_hardcover?_encoding=UTF8&me=) or [PDF](https://archive.org/details/Solid_Modelling_and_CAD_Systems)
- **[An Introduction to Solid Modeling]** on [Amazon](https://www.amazon.com/Introduction-Solid-Modeling-Martti-Mantyla/dp/0716780151/ref=sr_1_3?ie=UTF8&qid=1499247669&sr=8-3&keywords=An+Introduction+to+Solid+Modeling) [Author](http://www.cs.hut.fi/~mam/)
- **[Boolean Operations on Brep](https://www.cs.purdue.edu/homes/cmh/distribution/books/chap3.pdf)**