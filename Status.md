# Core:

- Entities:

   - [x] AiFace
   - [x] AiBone
   - [x] AiVertexWeight
   - [x] AiPrimitiveType
   - [x] AiAnimMesh
   - [x] AiMesh
   - [x] AiNode
   - [x] AiScene
   - [x] AiNodeAnim
   - [x] AiMeshAnim
   - [x] AiMeshMorphAnim
   - [x] AiAnimation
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

- assbin:
   - [x] importer
   - [ ] exporter
- stl:
   - [ ] importer
      - [x] with extention
      - [ ] extention-less
   - [ ] exporter
- obj, Wavefront
   - [ ] importer
      - [x] with extention
      - [ ] extention-less
   - [ ] exporter

- ply:
   - [ ] importer
      - [x] with extention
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