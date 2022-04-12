# Binary mesh files formal specification

Revision: 
* 0.3.0 - TDEngine2 0.6 [2022-04-03]
* 0.2.1 - TDEngine2 0.5 [2021-07-06]
* 0.2   - TDEngine2 0.5 [2021-06-21]
* 0.1   - TDEngine2 0.4 [2019-12-14]

The following specification covers main points of internal binary mesh format. All the exporters and importers should stick to this document to prevent invalid behaviour of your applications.

## Notation

## Preface

All the data that's stored within file should stay in little-endian byte order. The default winding order for faces is clock-wise one (CW).

A valid binary mesh file that could be correctly recognized by the engine should have the structure like below. ~~DEPRECATED (from 0.4). For now (version 0.4 of the engine) we assume to support only static meshes, so the structure doesn't contain information about skeletons, animations and etc.~~

Starting from version 0.5.x the binary format also supports skinned meshes too. The following functionality is presented in ~~**tde2MeshConverter.py**~~ **tde2_mesh_converter** utility. But the whole process of getting correctly working model is built in a few parts which are generating skeleton's resource file (*.skeleton file), generating mesh data (*.mesh file) and extracting animation tracks from the original DCC files. 

Skeletons can have up to 256 joints and each vertex can be impacted by 4 joints (weights are stored for only 3 of them the latter is just 1.0 - w_1 - w_2 - w_3.

TDEngine2's 0.6 version introduces a new variant of the format. For optimized storage the continuous block of memory is used to store all geometry data. Also the file doesn't contain iformation about scene anymore. Hierarchy's information is stored directly within sub-meshes blocks.

The format also supports level of details (LOD) for stored meshes. All LODs are stored at the end of a binary file. Therefore they cannot be displayed when the whole mesh is being rendered. All meshes that're related with LOD instances should contain **_LOD** suffix at their identifiers.

```
HEADER

MESH_DATA_ENTRY_1
    VERTICES
    NORMALS
    TANGENTS
    TEXCOORDS_0
    ...
    TEXCOORDS_N
    JOINT_WEIGHTS
    JOINT_INDICES
    COLOR
    FACES
  ...
MESH_DATA_ENTRY_M
  

```

Next sections of the document describes each section in details.

## Sections review

### Header
```
HEADER:
    'MESH' (4 bytes) - tag which is format's specific (ASCII string without null-terminating character)
    Version (4 bytes) - specifies revision of the format
    MeshesCount (4 bytes) - An amount of meshes to read
    Padding (4 bytes)
    
```

### Mesh entry's description

```
MESH_DATA_ENTRY_1
    ID = 0x4D48 (2 bytes) - tag-identifier
    Name (64 bytes) - null-terminating string (max length is 63 ASCII points)
    Vertex Count (4 bytes) - an amount of vertices
    Faces Count (4 bytes) - an amount of polygons (triangles only)
    ParentID (2 bytes) - identifier of a parent object, -1 if the object has no parent
    VERTICES
    [NORMALS]
    [TANGENTS]
    TEXCOORDS_0
    ...
    [TEXCOORDS_N]
    [COLOR]
    FACES
```

### Required mesh's chunks

```
VERTICES:
   ID = 0x01CD (2 bytes) - an identifier of the chunk
   Vertices Array (each vector's component is stored in 4 bytes)
```

```
TEXCOORDS_(i):
    ID = 0x02F(i) - an identifier of the chunk, last byte is changed per layer which the coordinates are attached to
    Coords Array (each uv is stored in 4 bytes because of alignment)
```

```
FACES:
   ID = 0x03FF
   Format (2 bytes) - Store the size of a single element (usually, 2 or 4)
   Array of integers (each element could occupy 2 or 4 bytes)
```

### Optional mesh's chunks

**tde2MeshConverter.py** contains a bunch of flags that allow to control should these chucks be written or not. For now optionals consist of normals and tangents blocks. Bitangents aren't stored, because they could be simply computed inside a vertex shader.

#### Normals block

Normals can be disabled using 
```bat
--skip_normals
```
flag. By default normals would be written into the mesh file.

```
NORMALS:
    ID = 0xA10E
    Array of vectors (each vector's component occupies 4 bytes)
```

#### Tangents block

```
TANGENTS:
    ID = 0xA2DF
    Array of vectors (each vector's component occupies 4 bytes)
```

```
COLORS:
    ID = 0xA342
    Array of vectors (each vector's component occupies 4 bytes)
```

```
JOINT_WEIGHTS:
    ID = 0xA401
    Array of the following blocks
    WeightsCount (2 byte) - A number of used joints (1 - 4), high order byte isn't used
    W1, W2, W3 (floats, each value occupies 4 bytes)
```

```
JOINT_INDICES
    ID = 0xA502
    Array of the following blocks
    IndicesCount (2 byte) - A number of used joints (1 - 4), high order byte isn't used
    I1, I2, I3, I4 (4 bytes per index, inactive slots are saved as -1) 
```