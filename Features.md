These are the features that the exporter from blender to Godot should support in future.
The elements I consider most important are the ones that cannot be easily created within Godot, and are:

 - Mesh Data
 - Collision mesh data
 - Animations (morph targets, skeletons, bone weights)

Materials are also very important, particularly adding support for blender 2.8's EEVEE materials.


***

The full list of intended features is:

- [x] Spatial
  - [x] Parenting Relationship
  - [x] Transformations
- [x] Camera

- [ ] Skeleton/Armatures

- [ ] MeshInstance
  - [x] Normals/Tangents/Position
  - [x] Vertex Colors
  - [x] UV/UV2 layers
  - [ ] Shapekeys
  - [ ] Bones/Weights
  - [x] Multiple material meshes

- [ ] Physics
  - [x] Rigid Bodies
  - [x] Static Bodies
  - [x] Kinematic Bodies
  - [x] Collision Shapes
    - [x] Matching Primitives (cube, capsule, sphere)
    - [x] Triangle Mesh
    - [x] Convex hull
    - [x] Composition from multiple collision shapes
  - [ ] Rigid Body Joints
    - [ ] Hinge Joints
    - [ ] Generic6DOFJoint
    - [ ] Cone Joint
    - [ ] Pin Joint
    - [ ] Slider Joint
  - [ ] Collision Geometry Only

- [ ] Materials
  - [x] Search for existing Godot Materials
  - [ ] Cycles/EEVEE Materials
    - [ ] Simple setup with Principled BSDF as main node + Image/value inputs
    - [ ] General node trees
    - [ ] Custom OSL shaders

- [x] Lights
  - [x] Spot Light
  - [x] Omni Light
  - [x] Directional Light

- [ ] Animation Keyframes

- [ ] Path3d
- [ ] Sound Sources
- [ ] Sprite3D (from image type empty)
- [ ] Particle System
- [ ] Environment/World Settings
