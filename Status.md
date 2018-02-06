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
- assxml:
   - [ ] importer
   - [x] exporter
- FBX:
   - [x] importer (with extension)
      - [x] binary
      - [x] ascii
   - [ ] exporter
- stl:
   - [x] importer (with extension)
   - [ ] exporter
- obj, Wavefront
   - [x] importer (with extension)
   - [ ] exporter

- ply:
   - [x] importer (with extension)
   - [ ] exporter

- dae, Collada:
   - [x] importer (with extension)
   - [ ] exporter

- md2:
   - [x] importer (with extension)

- md5:
   - [x] importer (with extension)

- x:
   - [x] importer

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
- [x] ValidateDataStructure
- [ ] ImproveCacheLocality
- [ ] RemoveRedundantMaterials
- [ ] FixInfacingNormals
- [ ] SortByPType
- [ ] FindDegenerates
- [ ] FindInvalidData
- [ ] GenUVCoords
- [ ] TransformUVCoords
- [ ] FindInstances
- [x] OptimizeMeshes
- [ ] OptimizeGraph
- [ ] FlipUVs
- [ ] FlipWindingOrder
- [ ] SplitByBoneCount
- [ ] Debone