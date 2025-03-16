# Blind Aligner

Tool to align newer style blinds without pull string as they are pushed up.
To use, add the following lines to the beginning of your file:
```
include <OpenSCAD/blind-aligner/blind-aligner.scad>
```

---

### blind-aligner()

**Usage**:
```openscad
 blind_aligner(blind_h, blind_d, part_w, wall_d, alignment_h);
```

**Description**:
Creates a blind aligning tool with given measurements. 

| Arguement     | Description                     |
|---------------|---------------------------------|
| `blind_h`     | Height of the blind             |
| `blind_d`     | Depth of the blind              |
| `part_w`      | Width of the part               |
| `wall_d`      | Thickness of the walls          |
| `alignment_h` | Height of the alignment section |

**Example**:
```openscad
blind_h = 15;
blind_d = 70;
part_w = 20;
wall_d = 3;
alignment_h = 50;

blind_aligner(blind_h, blind_d, part_w, wall_d, alignment_h);
```

**Result**:
[[https://github.com/ryanshores/repository/blob/main/blind-aligner/blind-aligner.png|Preview of the blind aligner]]