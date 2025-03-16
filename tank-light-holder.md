# Tank Light Holder

Tool to attach tank light to brackets. To use, add the following lines to the beginning of your file:
```
include <OpenSCAD/tank-light-holder/tank-light-holder.scad>
```

---

### tank_light_holder()

**Usage**:
```openscad
tank_light_holder(light_dims, tank_dims, wall_thickness);
```

**Description**:
Creates a tank light holder with given measurements.

| Arguement        | Description             |
|------------------|-------------------------|
| `light_dims`     | Dimensions of the light |
| `tank_dims`      | Dimensions of the light |
| `wall_thickness` | Thickness of the walls  |

**Example**:
```openscad
light_x = 100;
light_y = 30;
light_z = 10;
light_dims = [light_x, light_y, light_z];

tank_x = 80;
tank_y=50;
tank_z = 10;
tank_dims = [tank_x, tank_y, tank_z];

wall_thickness = 3;
tank_light_holder(light_dims, tank_dims, wall_thickness);
```

**Result**:

[[https://github.com/ryanshores/OpenSCAD/blob/main/tank-light-holder/tank-light-holder.png|Preview of the tank light holder]]