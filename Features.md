## Force Producers
*Force Producers* calculate the force applied to a point in space depending on the type of producer.  
Producers can individually apply a different type of force (Force, Acceleration, Impulse, VelocityChange, etc.)  
and can use additive or weighted blending to mix with other producers (of any type) that are using the same type of force.

These producers have multiple shared variables:
- *Preview*
  > Displays a Gizmo for the producer being displayed and its falloff. Changes Color based on Force Type and if the force is enabled.

- *Enable Force*
  > Togglable enables or disables producers from applying forces.

- *Force Type*
  > Determines which force type to apply from this producer. Force type includes some unique types for use in custom scripting.

- *Layer Mask*
  > Which layers to apply forces to.

- *Force Strength*
  > The strength of the forces being applied.

- *Importance*
  > Used to order producers for mixing and overwriting. The order of importance is (low to high): 1 to Infinity, then -1 to -Infinity, the 0 at the lowest importance.

- *Additive*
  > Toggles if this producer mixes with other producers. If true, it will always apply its force instead of mixing with other producers.

- *Invert*
  > Toggles if the direction of force should be inverted. Can be used to push objects away instead of pulling them in.

- *Falloff Range*
  > Determines how far out falloff reaches. Falloff creates a smooth transition from full-strength to 0-strength from the producer based on distance.

Currently, there are 5 types of Producers:

### Force Producer  
This is the base class of all other force producers. All it does is pull objects towards its origin from any distance.

![Force Producer](https://user-images.githubusercontent.com/57042424/167211987-917907c6-e1a1-4f51-b066-6d28c62132bf.gif)

### Force Surface  
Creates forces based on a mesh from a mesh collider or any other default collider shape. Force is determined by the distance from the surface and normal data from the mesh/collider.

![Force Surface](https://user-images.githubusercontent.com/57042424/167212031-199a2143-1ef4-4a78-bc84-43367fa5d0b0.gif)

Unique Variables:  
- *Force Range*
  > Determines how far from the surface of the mesh the full strength force will reach.
### Force Zone
Creates a force in one direction within a bounding box.

![Force Zone](https://user-images.githubusercontent.com/57042424/167212075-6d2320e4-33dc-43fa-b93f-72c4b0d6e62b.gif)

Unique Variables:  
- *Force Direction*
  > The direction in which force will be applied within this zone. Normalized at runtime. 
### Force Point
Does essentially the same as the Force Producer but with an inner radius and falloff. Creates spherical forces based on distance from a point in space. The inner range is determined by scale.

![Force Point](https://user-images.githubusercontent.com/57042424/167212115-87caffef-ffdc-4e0e-81fe-f0440695bde0.gif)

### Force Global
Creates a force in one direction for the entire scene.

![Force Global](https://user-images.githubusercontent.com/57042424/167212129-bde10627-209a-4bc7-afba-3164fe9fc608.gif)

(very good gif)  

Unique Variables:  
- *Force Direction*
  > The direction in which force will be applied within this zone. Normalized at runtime.  

## Rigidbody Force Receiver
Attach to a rigidbody to apply forces from *Force Providers* in the scene.

Variables:
- *Enable Forces*
  > If this object can actively receive forces from producers.

- *Use Layer Mask*
  > If this object should only receive forces from producers with correct layer masks, or if it should receive forces regardless of the layer mask.
