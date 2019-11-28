# Binary mesh files formal specification

The following specification covers main points of internal binary mesh format. 

All the data that's stored within file should stay in little-endian byte order.

A valid binary mesh file that could be correctly recognized by the engine should have the structure like below
```
HEADER
SCENE_DESC
  OBJECT_INFO_ENTRY
  ...
  OBJECT_INFO_ENTRY
DATA_SEGMENT
  OBJECT_DATA_ENTRY
    VERTICES
    NORMALS
    TANGENTS
    TEXCOORDS0
    ...
    TEXCOORDSN
    COLOR
    FACES
    MATERIALS
  ...
  OBJECT_DATA_ENTRY
```