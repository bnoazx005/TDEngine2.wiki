# Binary mesh files formal specification

The following specification covers main points of internal binary mesh format. All the exporters and importers should stick to this document to prevent invalid behaviour of your applications.

## Preface

All the data that's stored within file should stay in little-endian byte order.

A valid binary mesh file that could be correctly recognized by the engine should have the structure like below. For now (version 0.4 of the engine) we assume to support only static meshes, so the structure doesn't contain information about skeletons, animations and etc.

```
HEADER
SCENE_DESC
  OBJECT_INFO_ENTRY_1
  ...
  OBJECT_INFO_ENTRY_N
DATA_SEGMENT
  OBJECT_DATA_ENTRY_1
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
  OBJECT_DATA_ENTRY_M
```

Next sections of the document describes each section in details.

## Sections review

### Header
