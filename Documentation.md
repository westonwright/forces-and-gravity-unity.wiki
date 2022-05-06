# MonoBehaviors

## [ForceProducer](https://github.com/westonwright/forces-and-gravity-unity/blob/main/Runtime/Scripts/Monobehaviors/ForceProducer.cs)
This is the base class for the Force Producers.  
This force producer creates a force pulling points towards the origin of the producer. This producer does not use falloff and has an infinite range.
#### Properties:
* preview
  > Type: bool  
  > Default: true  
  > Set to true to display gizmos for this producer which should give an idea of its area of effect.
* enableForce
  > Type: bool  
  > Default: true  
  > If this is false, this producer cannot produce any forces.
* forceType
  > Type: ForceType  
  > Default: Acceleration  
  > This enum selection determines why type of force this producer should use.
* layerMask
  > Type: LayerMask  
  > Default: ~0 (Everything)    
  > Lets this producer mask out objects in specific layers
* forceStrength
  > Type: float  
  > Default: 9.8  
  > How strong the force emitted from this producer should be
* importance
  > Type: int  
  > Default: 1    
  > How to sort this producer when comparing to other producers for blending. Importance is ordered by 1(high) to infinity(low), then -1(high) to -infinity(low), then 0(lowest). Meaning, negative numbers are always less important than positive numbers, and 0 is always the least important. 
* additive  
  > Type: bool  
  > Default: false  
  > If additive blending is true, this producer will add its force regardless of other providers in the scene.
* invert
  > Type: bool
  > Default: false
  > If set to true, the direction of the force vector for this producer will be inverted.
#### Methods:
* EnableForce(bool)
  > Return: void  
  > Sets enableForce to the provided bool.
* ForceVector(Vector3)
  > Return: Vector3  
  > Returns the force vector from the provided point to the providers origin multiplied by forceStrength. Does not take strength into account.
* ForceVector(Vector3, out float)
  > Return: Vector3  
  > Returns the force vector from the provided point to the providers origin. Strength is always 1 with this provider.

### ForcePoint
Inherits from ForceProvider
#### Properties:
* falloffRange
  > Type: float  
  > Default: 10f
  > The distance from this providers central radius (max of local scale) where strength is 0.
#### Methods:
* ForceVector(Vector3)
  > Return: Vector3  
  > Returns the force vector from the provided point to the providers origin multiplied by forceStrength. Does not take strength into account.
* ForceVector(Vector3, out float)
  > Return Vector3  
  > Returns Returns the force vector from the provided point to the providers origin multiplied by forceStrength. If the point is outside the range of the falloff returns 0 instead. Also sets strength based on position in radius or falloff.

### ForceSurface
### ForceZone
### ForceGlobal

## Rigidbody Force Receiver
## MeshKDTree

# Static
## ColliderCalculations
## ForcesStaticMembers

# Classes
## KDTree
## VertTriList

# ScriptableObjects
## ForceManagerSO

# Enums
## ForceType