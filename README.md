_This project has been created as part of the 42 curriculum by rpinheir and chguerre_

## Description
The main goal of the project is to build a first person 3D game built with MinilibX.
The game is split in mainly 3 or 2 parts, depending on how the organisations goes:

### Engine:
The engine is what manages the player movement and it's coordinates. It is also in the engine where we calculate the raycasting to display the map accordingly to the 2D given .cub file and the player coordinates.
### Parsing
The parsing is the part of reading .cub files and gather all data that is necessary to build the game, starting player coordinates, map texture file path, ceiling and floor color are all parsed and then transferred to t he structures. From the start, the parsing reads and validates all config information and validates the map following the subject rules.

## Instructions
The game can be launched like this:
`make`
`./cub3D maps/valid/mandatory.cub`

To launch with bonus parts:
`make bonus`
`./cub3D maps/valid/office.cub`

Enable debug mode:
`make debug`
`./cub3D maps/valid/office.cub`

Enable bonus debug mode:
`make bonus-dbg`
``./cub3D maps/valid/office.cub``
## Ressources

### Articles
[FraN Byte guide](https://42-fran-byte-f94097.gitlab.io/docs/cub3d/cub3d-approach-en/#/)
[Lodev tutorial](https://lodev.org/cgtutor/raycasting.html)
[HackMd guide](https://hackmd.io/@nszl/H1LXByIE2#map-parsing-and-validating)
[Raycasting tutorial](https://www.youtube.com/watch?v=NbSee-XM7WA)


### AI usage
AI has been used as a research tool, useful to find guides and tutorials for specific parts and documentations informations hard to find.
