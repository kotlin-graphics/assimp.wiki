From now on,  
- Assimp in C++ is referred to as C++  
- Assimp Kotlin is referred to as Kotlin  

# In general
## Matrices
Matrices are column-based in Kotlin and row-based in C++. Furthermore, Kotlin identifiers of Matrix components (a0, b2, etc.) starts counting at 0, C++ starts counting at 1. 
When porting the code, this means that you should first decrease all numbers: a1 becomes a0, d4 becomes d3.
After this, you should swap rows and columns. This means that a1 becomes b0, because 'a' translates to 0, and 1 translates to 'b'.

## Material system
TODO

# mesh
## AiMesh
### textureCoords

When you are porting from C++ to Kotlin, you should remove hardcoded `0.0F` whenever an vector is added to textureCoords.
The `0.0F` indicates there is no valid value for that component of the vector.  
Kotlin uses a FloatArray instead of AiVector3D.  
Example:  

C++ code:  
`mesh->mTextureCoords[e][newIndex] = aiVector3D( tex.x, 1.0f - tex.y, 0.0f);`  

Kotlin code:  
`mesh.textureCoords[e][newIndex] = arrayOf(tex.x, 1.0f - tex.y)`  


`/** Vertex texture coords, also known as UV channels.`  
`* A mesh may contain 0 to AI_MAX_NUMBER_OF_TEXTURECOORDS per vertex. NULL if not present. The array is`  
`* numVertices in size. mNumUVComponents is not used.`  
`* This is the order:`  
`* [texture coordinate id][vertex][texture coordinate components]*/`  
`var textureCoords: MutableList<MutableList<FloatArray>> = mutableListOf(),`  

FloatArray represents a structure that is similar to C++'s AiVector3D.  
However, in contrast to C++, Kotlin is not limited to a max of 4 Dimensional arrays.  
C++ substitutes `0.0F` for the z component of an AiVector3D if `textureCoords[n]` is two dimensional.  
C++ substitutes `0.0F` for the y, and z component of an AiVector3D if `textureCoords[n]` is one dimensional.  
Kotlin does not substitute. The size of the FloatArray indicates the amount of dimensions.  
This means that you should look out for the use of a hardcoded 0.0F in for example: `AiVector3D(x, y-1, 0.0F)`  
It should be removed in the Kotlin code when you are porting the code.  