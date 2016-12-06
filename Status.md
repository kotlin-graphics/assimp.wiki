#Core:

- Entities:

   - [x] AiFace
   - [ ] AiBone, 90%
   - [x] AiVertexWeight
   - [x] AiPrimitiveType
   - [x] AiAnimMesh
   - [x] AiMesh
   - [ ] AiNode, 70%
   - [ ] AiScene, 70%
   - Material:
      - [x] AiTextureOp
      - [x] AiTextureMapMode
      - [x] AiTextureOp
      - [x] AiTextureType
      - [x] AiShadingMode
      - [x] AiTextureFlags
      - [x] AiBlendMode
      - [x] AiUVTransform
      - [x] AiMaterial
      - [x] AiMaterialColor
      - [x] AiMaterialTexture

# Formats:

- stl:
   - [ ] importer
      - [x] with extention
      - [ ] extention-less
   - [ ] exporter
- obj, Wavefront
   - [ ] importer
      -  [ ] with extention
           - [x] geometric data
           - [x] material data without texture
           - [ ] material data with texture
      - [ ] extention-less
   - [ ] exporter

- ply:
   - [ ] importer
      - [ ] with extention
      - [ ] extention-less
   - [ ] exporter

- dae, Collada:
   - [ ] importer
      - [x] with extention
      - [ ] extention-less
   - [ ] exporter

- md2:
   - [ ] importer
      - [ ] with extention, 80%
      - [ ] extention-less
- md5:
   - [ ] importer
      - [ ] with extention
      - [ ] extention-less
- fbx:
   - [ ] importer
      - [ ] with extention
      - [ ] extention-less


# Post-processing:
- [ ] CalcTangentSpace
- [ ] JoinIdenticalVertices
- [ ] MakeLeftHanded
- [ ] Triangulate
- [ ] RemoveComponent
- [ ] GenNormals
- [ ] GenSmoothNormals
- [ ] SplitLargeMeshes
- [ ] PreTransformVertices
- [ ] LimitBoneWeights
- [ ] ValidateDataStructure, 70%
- [ ] ImproveCacheLocality
- [ ] RemoveRedundantMaterials
- [ ] FixInfacingNormals
- [ ] SortByPType
- [ ] FindDegenerates
- [ ] FindInvalidData
- [ ] GenUVCoords
- [ ] TransformUVCoords
- [ ] FindInstances
- [ ] OptimizeMeshes
- [ ] OptimizeGraph
- [ ] FlipUVs
- [ ] FlipWindingOrder
- [ ] SplitByBoneCount
- [ ] Debone