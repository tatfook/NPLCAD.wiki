## NPL CAD Language Guide

Two sets of commands: node_operator, node_actions

### Sandbox API Implementation
All sandbox API is related to current node context.
- node_operator: such as translate(), color()
- node_action: such as cube()

Sandbox API mapping to low level CSG API, see below 
```lua
function operatorXXX(...)
   if(getNode():hasAction()) then
      push();
   end
   getNode():callXXX(...);
end

function push()
      local node = Node.create();
      getNode():addChild(node);
      setNode(node);
      return node;
end

function pop()
    local node = getNode();
    local parent = node:GetParent();
    if(parent) then
        setNode(parent);
    end
end

function actionXXX(...)
   local parent = getNode();
   parent:addChild(XXX:new(...));
end

```

### Examples:
Sandbox API and CSG API can be mixed in NPL CAD code. 
Each sandbox API is invoked on the current node context. i.e. getNode().

> no need to have a `main()` function in NPL cad code now. 

```lua
translate({5,0,0});
color("blue");
cube();
translate({3,0,0});
cube();

function createCube(x,y,z)
   push();
      translate(x,y,z);
      cube();
   pop();
end

push(); union();
   createCube(1,0,0);
   createCube(2,0,0);
pop();

-- directly calling cad API
local node_1 = Node.create("node_1");
node_1:setDrawable(CSGModel.createCube());
getNode():addChild(node_1);

-- inline or include XML text, *.ncad(lua), *.xml, *.stl files
include([[<Node id="3">
      <Model center="0,3,0" radius="1,1,1" color="1,0,0"/>
    </Node>]])

include_once ("part1.ncad");
include("part2.xml");
```

Internal scene nodes of above NPL code.
```
node( translate=5,0,0,  color="blue"){
    node(cube())
    node( translate=3,0,0){
           node(cube())
    }

    node (union){

       node(translate = 1,0,0){
          node(cube())
       }

       node(translate = 2,0,0){
          node(cube())
       }
    }


     node("node_1"){
         node(cube())
     }


     node("3"){
         node(model(center=0,3,0, radius=1,1,1, color=1,0,0));
     }


     include....
     include....

}
```

### sandbox API Reference

- basics:
   - include
   - include_once
   - echo | log | print
   - \_\_FILE\_\_: current filename
- scene context:
   - getNode
   - setNode
   - node(current node object)
   - push
```lua
push();
```
   - pop
```lua
pop();
```
- transformations:
   - translate
```lua
translate(x,y,z)
```
   - rotate
```lua
rotate(x,y,z);
```
   - scale
```lua
scale(x,y,z);
```
   - color
```lua
color(r,g,b);
color(1,0,0);-- red
```
- drawables:
   - circle
   - square
   - sphere
```lua
sphere();
sphere({
  radius = 1,
  slices = 16,
  stacks = 8,
  center = {0,0,0},
  color = {1,1,1},
});
```
   - cube
```lua
cube();
cube({
  radius = {1,1,1},
  center = {0,0,0},
  color = {1,1,1},
});
```
   - cylinder
```lua
cylinder();
cylinder({
  from = {0,-1,0},
  to = {0,1,0},
  radius = 1,
  radiusStart = 1,
  radiusEnd = 1,
  slices = 16,
  color = {1,1,1},
});
```
   - text
- boolean operations:
   - union
```lua
union();
```
   - difference
```lua
difference();
```
   - intersection
```lua
intersection();
```
- API namespaces:
   - Node: Node.create,...
   - CSGModel:
   - CSG:
### operator parameters
An operator will always use its child nodes as its parameters until pop().
Each boolean operator will create an anonymous node, which will enclose all child commands until its parent `pop()` range. 

### `pop` operation
`pop and push` are explicitly named nodes, which can be used to specify the range of commands within. 

`translate(1,0,0)` will translate relative to current transform. 
`translate(1,0,0, "world")` 