# Package file format specification

Revision: 
* 0.1   - TDEngine2 0.5.x [2022-01-25]

## Main structure

First of all all numeric values are stored in little endian bytes order as it's done for all other in-engine storage formats. The basic structure of the package file is same as Quake's family of PAK formats with some project changes. 

The packages support both compressed and uncompressed files no matter of their content. Inside an application they could be mount to virtual paths and all the data could be accessed in simple manner as they lie in physical file system.

The basic structure of the package file is presented below

```
HEADER - contains meta/helper information about stored data
FILES_ENTRIES - a block that consists of small blocks that describes packed file's properties
FILES_DATA - contiguous block of memory that contains files data
```

## Section review