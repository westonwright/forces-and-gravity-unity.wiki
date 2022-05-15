# [ForceCollider](https://github.com/westonwright/forces-and-gravity-unity/blob/main/Runtime/Scripts/Monobehaviors/Force%20Producers/ForceCollider.cs)

Inherits from [ForceProducer](https://github.com/westonwright/forces-and-gravity-unity/wiki/ForceProducer)

Creates forces pointing towards the surface of a collider in the scene. This works with any type of Unity collider. If using a mesh collider, a MeshColliderKDTree must also be active.

## Properties:
* forceRange
  > Access: private (exposed)  
  > Type: float  
  > Default: 5  
  > Falloff Range is the range beyond the Force Range where the forces produced smoothly transition to 0.
* falloffRange
  > Access: private (exposed)  
  > Type: float  
  > Default: 0  
  > Falloff Range is the range beyond the Force Range where the forces produced smoothly transition to 0  
* activationRadius
  > Access: private  
  > Type: float  
  > Default: 0  
  > Used in PointInRange() method to see if point is close enough for the Producer to activate. Its value is set in the UpdateProducer() method.
* forceCollider
  > Access: private  
  > Type: Collider
  > Default: null  
  > The collider to be used as the surface for this Producer. The refrence is set in Awake().

## Methods:
* Awake()
  > Access: private  
  > Return: void  
  > Used for general setup and initialization. Grabs collider from object and handles additional cases if the collider is a mesh collider.  
* SetFalloffRange(float)
  > Access: public  
  > Return: void  
  > Changes the Falloff Range for this producer to the provided float and then calls UpdateProducer()
* SetForceRange(float)
  > Access: public  
  > Return: void  
  > Changes the Force Range for this producer to the provided float and then calls UpdateProducer()
