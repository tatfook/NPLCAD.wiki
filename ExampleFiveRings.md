```lua
-- 奥运五环
local radius = 10;
local inner_radius = radius * 0.8;
local thickness = 4;  -- thickness

local positions = {
  {-22, 0, 0 },
  {-11, 0, -9 },
  {0, 0, 0 },
  {11, 0, -9 },
  {22, 0, 0 },
  {-22, 0, 0 },
}

local function CreateRing(position)
   push();
     translate(position);
        difference();
          cylinder({ r = radius, h = thickness });
          cylinder({ r = inner_radius, h = thickness } );
   pop();
end


union();
scale(0.2);
for i=1, #positions do
    CreateRing(positions[i]);
end
```