Welcome to the OpenSCAD wiki!

# Getting started
install freecad

```bash
# Put the folder onto your path
echo 'export PATH=$PATH:$HOME/Documents/openscad' >> ~/.bashrc
```

## New Part
1. Create new folder with model name
`/OpenSCAD/part-name`

2. Create scad file in folder with model name 
`/OpenSCAD/part-name/part-name.scad`

3. Model part in scad file

### Previewing Part

from directory run `generate-exports.py `
with
    `--dry-run`
        places files in draft folder (ignored by git)
    `--export-types` for draft preview
        file type export `stl csg step png all`
        **default** `png step`

for preview with default exports
```bash
/part-name ../scripts/generate-exports.py --dry-run
```

### Exporting Part

for final version with all exports
```bash
/part-name ../scripts/generate-exports.py --export-types all
```