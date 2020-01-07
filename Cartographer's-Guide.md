- Sprite's size should be square sized, where 1 tile equals 1 meter, and 1/4 of a tile equals 1 meter of height. Afterward, place it with its tileset in the corresponding area.

**NOTE:** When making a tileset (A complete set of tiles), make sure they are all using the same image size.
  - Tileset definition
    - Wall
      - The highest of the structural layers, wall tiles are above the floor level.
    - Floor
      - The middle structural layer, which the game plays on.
    - Platform
      - Tiles that can be placed on hole tiles. The top of the platform is at the height of the top of the floor tiles.
    - Hole
      - The lowest of the base tile types, this represents holes, but can also feature lava, water, and other tiles below the floor level that cannot be traversed.
    - Other
      - These are decorations, positionable on any layer.