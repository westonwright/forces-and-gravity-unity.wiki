# [ForceSurface](https://github.com/westonwright/forces-and-gravity-unity/blob/main/Runtime/Scripts/Monobehaviors/ForceSurface.cs)

Inherits from [ForceProducer](https://github.com/westonwright/forces-and-gravity-unity/wiki/ForceProducer)

Placeholder

## Properties:
* forceRange
  > Type: float  
  > Default: 5  
  > How far the full-strength force extends out from the surface.
* falloffRange
  > Type: float  
  > Default: 0
  > The distance from this providers inner range where strength is 0.

## Methods:
* ForceVector(Vector3)
  > Return: Vector3  
  > Uses ColliderCalculations to get the closest point on the surface of the provider's collider, with reference to the normal from that point. Returns the inverted normal (pointing down towards the surface) multiplied by forceStrength.
* ForceVector(Vector3, out float)
  > Return: Vector3  
  > Uses ColliderCalculations to get the closest point on the surface of the provider's collider, with reference to the normal from that point. Uses that point to determine distance from surface, which is used to determine strength. Returns the inverted normal (pointing down towards the surface) as well as setting strenth.
* UpdateActivationRadius()
  > Return: void  
  > Use this to update the mesh/collider data for this provider. Needs to be called if the provider has changed position, scale, or rotation.

