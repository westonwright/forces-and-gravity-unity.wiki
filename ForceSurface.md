# [ForceSurface](https://github.com/westonwright/forces-and-gravity-unity/blob/main/Runtime/Scripts/Monobehaviors/ForceSurface.cs)

Inherits from [ForceProducer](https://github.com/westonwright/forces-and-gravity-unity/wiki/ForceProducer)

Creates forces pointing toward the surface of a Shape in the scene. This works with any type of Shape from this package. If using a MeshShape, a MeshShapeKDTree must also be active.

## Properties:
* forceRange
  > Type: float  
  > Default: 5  
  > How far the full-strength force extends out from the surface.
* falloffRange
  > Type: float  
  > Default: 0
  > Falloff Range is the range beyond the Force Range where the forces produced smoothly transition to 0.
* bounds
  > Type: Bounds  
  > Default: null  
  > The bounds encompasses the Shape and its Force Range and Falloff Range and is used in the PointInRange() method. It is defined in the UpdateProducer() method and is created by the Shape assigned to this creator through the GetExpandedBounds() method on the shape.
* baseShape
  > Type: BaseShape  
  > Default: null  
  > This is the shape used to define the ForceSurface. This reference is initialized in Awake().

## Methods:
* Awake()
  > Access: private  
  > Return: void  
  > Used for general setup and initialization. Grabs Shape from object and handles additional cases if the Shape is a mesh collider.  
* SetFalloffRange(float)
  > Access: public  
  > Return: void  
  > Changes the Falloff Range for this producer to the provided float and then calls UpdateProducer()
* SetForceRange(float)
  > Access: public  
  > Return: void  
  > Changes the Force Range for this producer to the provided float and then calls UpdateProducer()

