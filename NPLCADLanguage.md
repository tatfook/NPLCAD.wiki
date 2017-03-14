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
- space stack operations:
   - push
   - pop
```lua
push();
pop();
```
- boolean operations:
   - union
   - difference
   - intersection
```lua
union();
difference();
intersection();
```
- transformations:
   - translate
   - rotate
   - scale
```lua
translate({0,0,10});		--create a new parent node and set translation value 
translate({0,0,10},obj);	--set translation value with obj  

rotate(2);				--create a new parent node and set rotation value          
rotate(2,obj);			--set rotation value with obj          
rotate({1,2,3});		--create a new parent node and set rotation value          
rotate({1,2,3},obj);	--set rotation value with obj  

scale(2);			--create a new parent node and set scale value          
scale(2,obj);		--set scale value with obj          
scale({1,2,3});		--create a new parent node and set scale value          
scale({1,2,3},obj); --set scale value with obj  
```
- color [css3-color](http://www.w3.org/TR/css3-color/)
```lua
color({r,g,b});		--create a new parent node and set color value 
color({r,g,b},obj);     --set color value with obj 
color(color_name);	--create a new parent node and set color value with color name
color(color_name,obj)	--set color value with obj 
```
- drawables:
   - cube
   - sphere
   - cylinder
- cube
```lua
cube(); 
cube(1);
cube({size = 1});
cube({size = {1,2,3}});
cube({size = 1, center = true}); -- default center:false
cube({size = 1, center = {true,true,false}}); -- individual axis center true or false

local c = cube();
color("red",c);
```
- sphere
```lua
sphere();                          
sphere(1);
sphere({r = 2});                    -- Note: center = true is default 
sphere({r = 2, center = false});    
sphere({r = 2, center = {true, true, false}}); -- individual axis center 
sphere({r = 2, fn = 100 });

local sp = sphere();
color("red",sp);
``` 
   - cylinder
```lua
cylinder({r = 1, h = 10});                 
cylinder({d = 1, h = 10});
cylinder({r = 1, h = 10, center = true});   -- default: center = false
cylinder({r = 1, h = 10, center = {true, true, false}});  -- individual x,y,z center flags
cylinder({r1 = 3, r2 = 0, h = 10});
cylinder({d1 = 1, d2 = 0.5, h = 10});
cylinder({from = {0,0,0}, to = {0,0,10}, r1 = 1, r2 = 2, fn = 50});

local cy = cylinder();
color("red",cy);
```
- include
```lua
include("a.npl")
include("b/c.npl")
```
- Parameter definitions
```lua
defineProperty({
	{ name =  'key_group',		type =  'group',		caption =  'Group' }, 
	{ name =  'key_choice',		type = 'choice',		caption = 'Choice:', values = {0, 1}, initial = 1, captions = {"No", "Yes"} },
    { name =  'key_text',		type =  'text',			initial =  '', size =  20, maxLength =  20, caption =  'Text', placeholder =  '20 characters' }, 
    { name =  'key_int',		type =  'int',			initial =  20, min =  1, max =  100, step =  1, caption =  'Int' }, 
    { name =  'key_float',		type =  'float',		initial =  0, caption =  'Float' }, 
    { name =  'key_checkbox',	type =  'checkbox',		checked =  true, initial =  '20', caption =  'Checkbox' }, 
	--radio:passed faild.
    --{ name =  'key_radio',		type =  'radio',		initial =  '', checked = true, caption =  'Radio' }, 
    { name =  'key_color',		type =  'color',		initial =  '#FFB431', caption =  'Color' }, 
    { name =  'key_date',		type =  'date',			initial =  '', min =  '1915-01-01', max =  '2015-12-31', caption =  'Date', placeholder =  'YYYY-MM-DD' }, 
    { name =  'key_email',		type =  'email',		initial =  '', caption =  'Email' }, 
    { name =  'key_password',	type =  'password',		initial =  '', caption =  'Password' }, 
    { name =  'key_url',		type =  'url',		initial =  '', caption =  'Url' }, 
    { name =  'key_slider',		type =  'slider', initial =  3, min =  1, max =  10, step =  1, caption =  'Slider' }, 
});
function output(name)
	local key  = "key_" .. name;
	local v = get(key);
	local s = name .. ":" .. v;
	log(s);
end
output("choice");
output("text");
output("int");
output("float");
output("checkbox");
--output("radio");
output("color");
output("date");
output("email");
output("password");
output("url");
output("slider");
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