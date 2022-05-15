# [ForceProducer](https://github.com/westonwright/forces-and-gravity-unity/blob/main/Runtime/Scripts/Monobehaviors/Force%20Producers/ForceProducer.cs)
This is the base class for the Force Producers and can't/shouldn't be used directly.
Force producers individually define how they create forces in the scene and are managed by the ForceManagerSO.  
## Properties:
* isStatic
  > Access: public  
  > Type: bool  
  > Default: false
  > Set to true to prevent the Producer from updating any critical positional data. This saves on performance but should only be set to true for Producers that will not be moving.
* preview
  > Access: protected (exposed)  
  > Type: bool  
  > Default: true  
  > Set to true to display gizmos for this producer which should give an idea of its area of effect.
* enableForce
  > Access: public  
  > Type: bool  
  > Default: true  
  > If this is false, this producer cannot produce any forces.
* forceType
  > Access: public (readonly)  
  > Type: ForceTypeSO  
  > Default: ForceSO
  > This ForceTypeSO field determines what type of force this producer should use. You can set this in the inspector
* layerMask
  > Access: public  
  > Type: LayerMask  
  > Default: ~0 (Everything)    
  > Lets this producer mask out objects in specific layers
* forceStrength
  > Access: protected (exposed)  
  > Type: float  
  > Default: 9.8  
  > How strong the force emitted from this producer should be
* importance
  > Access: public  
  > Type: int  
  > Default: 1    
  > How to sort this producer when comparing to other producers for blending. Importance is ordered by 1(high) to infinity(low), then -1(high) to -infinity(low), then 0(lowest). Meaning, negative numbers are always less important than positive numbers, and 0 is always the least important. 
* additive  
  > Access: public  
  > Type: bool  
  > Default: false  
  > If additive blending is true, this producer will add its force regardless of other providers in the scene.
* invert
  > Access: public  
  > Type: bool  
  > Default: false
  > If set to true, the direction of the force vector for this producer will be inverted.
* forceManagerSO
  > Access: protected  
  > Type: ForceManagerSO  
  > Default: null. This reference is set up in the OnEnable() method  
  > This is a reference the ForceManagerSO which manages all ForceProducers in the game. ForceProducers add themselves to the Manager's list of Producers to manage.  
* needsUpdate
  > Access: protected  
  > Type: bool  
  > Default: true
  > This is set internally when this ForceProducer needs to update any critical information about itself. It is initialized to true to ensure the Producer is properly set up when it is first created.  
## Methods:
* OnDrawGizmos()
  > Access: protected  
  > Return: void  
  > Draws preview gizmos for this Producer. All producers override this to have their own gizmo representation.
* DrawArrow(Color, Vector3, Quaternion, Vector3, float)
  > Access: protected  
  > Return: void  
  > Draws an arrow with a given Color at a given position, rotation, and scale. The arrow is scaled by a provided magnitude.
* Reset()
  > Access: protected  
  > Return: void  
  > Initializes the Producer in the editor. It is important that derived classes still run through this base method to ensure all references get set up correctly.
* Cleanup()
  > Access: protected  
  > Return: void  
  > Typically called from Reset(), OnValidate(), or OnEnable() to clean any values that were set by the user and make sure the Producer is set up for optimal usage.
* OnValidate()
  > Access: protected  
  > Return: void  
  > Used to check values just set by the user in the inspector and correct anything that might have gone awry.
* OnEnable()
  > Access: protected  
  > Return: void  
  > Used to add this Producer to the ForceManager whenever gameplay starts or this Producer is created. If this is overridden by a derived class it is important to still add the Producer to the ForceManager.
* OnDisable()
  > Access: protected  
  > Return: void  
  > Used to remove this Producer from the ForceManager whenever gameplay ends or this Producer is destroyed. If this is overridden by a derived class it is important to still remove the Producer from the ForceManager.
* EnableForce(bool)
  > Access: public  
  > Return: void  
  > Sets enableForce to the provided bool. Allows any additional necessary methods to be called.
* ForceVector(Vector3)
  > Access: public  
  > Return: Vector3  
  > Producers use this to provide a force at a given position based on the rules defined by that Producer's derived class. This version of the method does not return an additional strength but instead bakes the strength into the returned Vector3 3. eg. this method will return: (0, .25, .5) instead of: (0, .5, 1) with a strength of .5
* ForceVector(Vector3, out float)
  > Access: public  
  > Return: Vector3  
  > Producers use this to provide a force at a given position based on the rules defined by that Producer's derived class. This version of the method also returns its force vector at full strength with an additional strength value used for weighted mixing in the ForceManager with other producers.
* PointInRange(Vector3)
  > Access: public  
  > Return: bool  
  > This method determines if a supplied point is within range the range of this Producer efficiently. This is primarily used to skip unnecessary costly calculations for points that wouldn't be affected by this Producer. Each derived class has its own implementation for this method.
* UpdateProducer()
  > Access: public  
  > Return: void  
  > On non-static Producers, this is called to update any necessary information about this collider like its bounding box, position, etc. 