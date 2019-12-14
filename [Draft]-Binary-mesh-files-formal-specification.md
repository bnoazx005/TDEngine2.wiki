# Binary mesh files formal specification

The following specification covers main points of internal binary mesh format. All the exporters and importers should stick to this document to prevent invalid behaviour of your applications.

## Preface

All the data that's stored within file should stay in little-endian byte order.

A valid binary mesh file that could be correctly recognized by the engine should have the structure like below. For now (version 0.4 of the engine) we assume to support only static meshes, so the structure doesn't contain information about skeletons, animations and etc.

```
HEADER

GEOMETRY_SEGMENT
  MESH_DATA_ENTRY_1
    VERTICES
    NORMALS
    TANGENTS
    TEXCOORDS_0
    ...
    TEXCOORDS_N
    COLOR
    FACES
    MATERIALS
  ...
  MESH_DATA_ENTRY_M

SCENE_DESC
  OBJECT_INFO_ENTRY_1
  ...
  OBJECT_INFO_ENTRY_N
```

Next sections of the document describes each section in details.

## Sections review

### Header
```
HEADER:
    'MESH' (4 bytes) - tag which is format's specific (ASCII string without null-terminating character)
    Scene desc Offset (4 bytes) - offset from the beggining of the file to SCENE_DESC section
    
```

### Scene's description

```
SCENE_DESC:
    ID = 0x12 (2 bytes) - tag-identifier
    Objects count (2 bytes) - amount of objects that the scene contains within
    OBJECTS_INFO_ENTRY_1 .. OBJECTS_INFO_ENTRY_N

```

### Mesh entry's description

```
MESH_DATA_ENTRY_1
    Object ID (2 bytes) - unique identifier of the mesh entry
```