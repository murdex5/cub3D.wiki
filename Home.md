Welcome to the cub3D wiki!

Map data must appear last in the configuration file and be properly enclosed.

Valid characters:
  0     <- Floor (walkable area)
  1     <- Wall
  N     <- Player spawn facing North
  S     <- Player spawn facing South
  E     <- Player spawn facing East
  W     <- Player spawn facing West
  space <- Empty area (must not be accessible)

Examples of valid maps:
  ✅ Map fully enclosed by walls ('1')
  ✅ Contains exactly one player position (N, S, E, or W)
  ✅ No gaps or holes in wall boundaries
  ✅ All walkable areas ('0') are enclosed

Rules:
  • Map must be completely enclosed by walls ('1').
  • Exactly one player position (N, S, E, or W) is required.
  • No empty lines allowed within map data.
  • Spaces inside the map must not be adjacent to walkable areas.
  • All walkable areas ('0') must be fully enclosed.
  • Map must appear after textures and colours.

Note: The structure above is for illustration purposes only.