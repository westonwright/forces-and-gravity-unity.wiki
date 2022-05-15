# [ForceGlobal](https://github.com/westonwright/forces-and-gravity-unity/blob/main/Runtime/Scripts/Monobehaviors/Force%20Producers/ForceZone.cs)

Inherits from [ForceProducer](https://github.com/westonwright/forces-and-gravity-unity/wiki/ForceProducer)

Creates a force in a single direction for the entire scene. This could essentially work as baseline gravity for the entire scene.

## Properties:
* forceDirection
  > Type: Vector3  
  > Default: (0, -1, 0)  
  > This is the direction used for applying forces to objects in the scene.

## Methods:
* SetForceDirection(Vector3)
  > Access: public  
  > Return: void  
  > Changes the Force Direction for this producer to the provided vector.