## 语法提议
- https://en.wikibooks.org/wiki/OpenJSCAD_User_Guide
- https://coding.net/s/28a53e09-78ff-4c9c-ad9f-64b7d667aa57
- https://en.wikibooks.org/wiki/OpenSCAD_User_Manual/Using_the_2D_Subsystem


OpenJscad
```
rotate([90,15,30],obj);       // openscad like
rotate(90,[1,0.25,0.5],obj);  //    ''

obj.rotateX(90);              // object-oriented
obj.rotateY(45);
obj.rotateZ(30);
```

Openscad
```
linear_extrude(height = 10, center = true, convexity = 10, twist = 0)
translate([2, 0, 0])
circle(r = 1);
```

### NPL CAD 语法
目前NPL CAD语法更接近openscad, 我们另外一个项目[[MetaProgramming]]正在加入新语法，可代替`Push, pop`

之前所有的CSG都是全局Transform之后再做运算的（2 Passes）。 目前这种形式对于2D，Extrude, mirror等操作不可行了。 
我们要改Transform的运算到每个节点的运算之后。 但是要避免大量的Matrix变换。 例如对于平移，放缩，Rotate可单独处理。 

总的来说， 我们以Openscad的语法为主。 关于面向对象的写法， 我计划引入新的语法，如下

对于面向对象的写法， 考虑引入drop()方法。 将对象从Tree中移除。用output重新加入回来。
```
translate({3,0,0})
-- drop object to make it object-oriented
local a = sphere(1):drop();
a.translate({2,0,0})
translate({0,1,0})
   output(a)
```

另外我们也可以将一个节点Drop掉， 例如：
```
push()
  circle(r = 1);
  translate({2,0,0})
  circle(r = 1);
pop()
-- one can also use `local a = pop():drop()`
local a = drop(); -- drop the last node

a:rotate({45,0,0})
translate({0,1,0})
   output(a);
```

## 最理想的情况
最理想的情况是,通过多个Pass，同时支持Local和Global两种Transform. 这个对于未来Progressive Multi-threaded Rendering|Debugging 也有好处。 也就是当渲染时间很长时， 可以提前将一些部件先渲染出来。 

渲染多几个Pass， 对于受到影响的Node, 例如包含Mirror， Extrude等指令的Node， 在第一个Pass中渲染。 