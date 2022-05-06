# MonoBehaviors

## [ForceProducer](https://github.com/westonwright/forces-and-gravity-unity/wiki/Force-Producer)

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