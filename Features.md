## Force Producers
*Force Producers* calculate the force applied to a point in space depending on the type of producer.  
Producers can individually apply a different type of force (Force, Acceleration, Impulse, VelocityChange) and can use additive or weighted blending to mix with other producers.
You can create arbitrary types of 'force' and decide how you want them to affect objects in your scene through your own code or built-in systems. These custom forces can also selectively mix with other custom forces and use Layer Masks for further specification.

All Force Producers inherit from the the 'ForceProducer' class and have some variables in common:
- *Preview*
  > Displays a Gizmo for the producer being displayed and its falloff. Changes Color based on Force Type and if the force is enabled.

- *Enable Force*
  > Togglable enables or disables producers from applying forces.

- *Force Type*
  > Determines which force type to apply from this producer. Force Types are Scriptable Objects which give some information about how they should behave. There are 4 included with the package but it is easy to create more to fit your needs.

- *Layer Mask*
  > Which layers to apply forces to.

- *Force Strength*
  > The strength of the forces being applied.

- *Importance*
  > Used to order producers for mixing and overwriting. The order of importance is (low to high): 1 to Infinity, then -1 to -Infinity, the 0 at the lowest importance.

- *Additive*
  > Toggles if this producer mixes with other producers. If True, it will always apply its force instead of mixing with other producers.

- *Invert*
  > Toggles if the direction of force should be inverted. Can be used to push objects away instead of pulling them in.

Currently, there are 5 types of Producers in addition to the base class:

### Force Surface  
Creates forces based on a 'Shape' component. We'll cover shapes later. Force is determined by the distance from the surface and normal data from the Shape.

![Force Surface Gif](https://user-images.githubusercontent.com/57042424/167212031-199a2143-1ef4-4a78-bc84-43367fa5d0b0.gif)

Unique Variables:  
- *Force Range*
  > Determines how far from the surface of the mesh the full strength force will reach.

- *Falloff Range*
  > Determines how far out falloff reaches. Falloff creates a smooth transition from full-strength to 0-strength based on distance from the producer.

### Force Collider
This is functionally the same as the Force Surface but uses Unity's built-in colliders to define its shape. This works with all types of colliders.

### Force Zone
Creates a force in one direction within an area defined by a 'Shape'. 

![Force Zone Gif](https://user-images.githubusercontent.com/57042424/167212075-6d2320e4-33dc-43fa-b93f-72c4b0d6e62b.gif)

Unique Variables:  
- *Force Direction*
  > The direction in which force will be applied within this zone. Normalized at runtime. 

### Force Point
Applies a force towards a single point in space with an inner radius and falloff. The inner range is determined by scale.

![Force Point Gif](https://user-images.githubusercontent.com/57042424/167212115-87caffef-ffdc-4e0e-81fe-f0440695bde0.gif)

### Force Global
Creates a force in one direction for the entire scene.

![Force Global](https://user-images.githubusercontent.com/57042424/167212129-bde10627-209a-4bc7-afba-3164fe9fc608.gif)

(very good gif)  

Unique Variables:  
- *Force Direction*
  > The direction in which force will be applied within this zone. Normalized at runtime.  

## Shapes
Shapes are components you can add to game objects to define an area or surface where forces should be applied. Shapes can either be pre-defined 3D objects with SDF and other properties, or can be a Mesh. It should be possible to create your own custom shapes to fit your needs if necessary. All shapes handle drawing their own Gizmos and creation of Bounding Boxes for culling.

Currently there are 5 Shapes including an unusable base class:

### ![BoxShape Icon](https://user-images.githubusercontent.com/57042424/168457907-d388c3ed-513d-45b2-8a01-e22522dc9bbb.png) Box Shape 

This is one of the simplest shapes. It defines a box within the scene.

![Box Shape Gif](https://user-images.githubusercontent.com/57042424/168430690-2cd5df47-deab-46c2-9a38-a0162a53ca64.png)

### ![Sphere Shape Icon](https://user-images.githubusercontent.com/57042424/168457970-15fb71b1-ed9f-4166-b82b-e2bd95fadec2.png) Sphere Shape
This is very similar to the box shape but defines a sphere instead!

![Sphere Shape Gif](https://user-images.githubusercontent.com/57042424/168430750-448d46b8-717a-4845-96ff-e847e7d95739.png)

### ![Capsule Shape Icon](https://user-images.githubusercontent.com/57042424/168457980-95f9c4b3-1479-442c-92a0-f10caf526683.png) Capsule Shape
This creates a capsule shape with the same scaling rules as Unity's capsule colliders.

![Capsule Shape Gif](https://user-images.githubusercontent.com/57042424/168432014-3c303b60-88b2-448c-9c01-e6777718d6c9.png)

### ![Plane Shape Icon](https://user-images.githubusercontent.com/57042424/168457989-0f399607-aa37-4277-b2f3-7ec565847871.png) Plane Shape
Creates a plane that only applies forces 'above' the plane.

![Plane Shape Gif](https://user-images.githubusercontent.com/57042424/168432461-8b90eb3e-df31-4c9f-bd56-79935d68abc2.png)

### ![Mesh Shape Icon](https://user-images.githubusercontent.com/57042424/168457999-52a658c6-bf8f-44c6-be37-67f479247035.png) Mesh Shape
Creates a Shape with any mesh. Meshes can be convex or non-convex, but lower poly meshes are recommended for performance.

![Mesh Shape Gif](https://user-images.githubusercontent.com/57042424/168432732-d731212a-b115-4206-9a40-bb7ad233b548.png)

## ![Force Rigidbody Icon](https://user-images.githubusercontent.com/57042424/168458004-6566d001-71fd-461d-9105-808d15d6b8d9.png) Rigidbody Force Receiver
Attach to a rigidbody to apply forces from *Force Producers* in the scene.

Variables:
- *Enable Forces*
  > If this object can actively receive forces from producers.

- *Ignore Layer Mask*
  > If this object should only receive forces from producers with correct layer masks, or if it should receive forces regardless of the layer mask.
