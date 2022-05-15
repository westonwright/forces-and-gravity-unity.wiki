# [ForcePoint](https://github.com/westonwright/forces-and-gravity-unity/blob/main/Runtime/Scripts/Monobehaviors/Force%20Producers/ForcePoint.cs)

Inherits from [ForceProducer](https://github.com/westonwright/forces-and-gravity-unity/wiki/ForceProducer)

Creates forces pointing towards a point in the scene. Changing the scale of the object gives the point a radius where forces will be at full strength. 

## Properties:
* falloffRange
  > Access: protected (exposed)  
  > Type: float  
  > Default: 10  
  > Falloff Range is the range beyond the radius where the forces produced smoothly transition to 0  
* radius
  > Access: private  
  > Type: float  
  > Default: 0  
  > Forces within the radius will be at full strength. The radius is set in the UpdateProducer() method and is defined as the maximum value from the local scale vector.  
## Methods:
No unique methods