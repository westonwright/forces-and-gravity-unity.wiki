# [ForceZone](https://github.com/westonwright/forces-and-gravity-unity/blob/main/Runtime/Scripts/Monobehaviors/Force%20Producers/ForceZone.cs)

Inherits from [ForceProducer](https://github.com/westonwright/forces-and-gravity-unity/wiki/ForceProducer)

Creates a force in a single direction within the area of a Shape. This works with any type of Shape from this package.

## Properties:
* forceDirection
  > Type: Vector3  
  > Default: (0, -1, 0)  
  > This is the direction used for applying forces to objects inside the Producer.
* falloffRange
  > Type: float  
  > Default: 0
  > Falloff Range is the range beyond the surface of the Shape where the forces produced smoothly transition to 0.
* bounds
  > Type: Bounds  
  > Default: null  
  > The bounds encompasses the Shape and its Falloff Range and is used in the PointInRange() method. It is defined in the UpdateProducer() method and is created by the Shape assigned to this creator through the GetExpandedBounds() method on the shape.
* baseShape
  > Type: BaseShape  
  > Default: null  
  > This is the shape used to define the ForceZone. This reference is initialized in Awake().

## Methods:
* Awake()
  > Access: private  
  > Return: void  
  > Used for general setup and initialization. Grabs Shape from object and handles additional cases if the Shape is a mesh shape.  
* SetForceDirection(Vector3)
  > Access: public  
  > Return: void  
  > Changes the Force Direction for this producer to the provided vector.
* SetFalloffRange(float)
  > Access: public  
  > Return: void  
  > Changes the Falloff Range for this producer to the provided float and then calls UpdateProducer()
