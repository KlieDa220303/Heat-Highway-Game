# Heat highway (Game) Deign Guidelines Document
Programmierung in englisch
[docs](https://docs.godotengine.org/en/stable/index.html)
## namensgebung
variablen und node usw. namen im snake case (wie im godot standard) mit _ getrennt und klein zb. heat_highway
[best practices (bitte beachten)](https://docs.godotengine.org/en/stable/tutorials/best_practices/index.html)
## datei struktur erstellung

- blenderfiles in einen seperaten folder außerhalb des spiels, keine blender datein im godot projekt context, nur exportierte ergebnisse.
  - das selbe gilt mit anderen ähnlichen projektdatein (zb voxel software)
- folder anlegung beispiel:
  - root
    - scenes
      - buildings
        - heat_pump
          - mesh.glb
          - script
          - node
  - general assets folder nur für sachen die oft in anderen datein oder in anderen teilen der struktur genutzt werden alles andere was zb. nur die heatpump braucht gehört in den dazugehörigen ordner wie zb. mesh und textur/material
- autoloads folder (datei struktur regeln gelten auch)
- sonst godot standards (best practices)

## export formate
- müssen wir uns noch drauf einigen aber alle exporte aus blender sollten das selbe format haben, selbes gilt für voxel software

## programmierung
- snake case
- gdscript
- immer typing verwenden