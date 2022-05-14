
## Creating Your Own Force Producer

```c#
// This Force Producer will create a force in the 
// direction of a given point from the world origin

// must inherit from ForceProducer!
public class ForceProducerExample : ForceProducer
{
    // you can declare any custom variables or methods
    // consider adding some Gizmos to make it more clear what your ForceProducer is doing
    // the DrawShapeGizmo() override allows other components to use this shape to draw 
    // itself at different sizes and is useful for visualization.

    // adding and removing this Force Producer to the ForceManagerSO is critical!
    // the base Force Producer class does this for us in OnEnable and OnDisable
    // if you override OnEnable or OnDisable you must add 
    // this Force Producer to the ForceManagerSO manually!
    // this is what that process looks like:
    /*
    protected override void OnEnable()
    {
        forceManagerSO = ForcesStaticMembers.forceManagerSO;
        if (forceManagerSO != null)
        {
            forceManagerSO.AddForceProducer(this);
        }
    }

    protected override void OnDisable()
    {
        if (forceManagerSO != null)
        {
            forceManagerSO.RemoveForceProducer(this);
        }
    }
    */

    // called from ForceManager
    // return force vector for provided point. Use whatever calculation you want
    // bakes the strength into the vector instead of returning it as a separate value
    // this is used for additive blending
    public override Vector3 ForceVector(Vector3 point)
    {
        return point.normalized * forceStrength;
    }

    // set strength for weighted mixing
    // if strength is 0, the force will have no effect
    // if strength is 1, the force will completely saturate the weighted mixing
    // in other force producers, strength is determined by falloff
    public override Vector3 ForceVector(Vector3 point, out float strength)
    {
        strength = 1;
        // this would just move the point further from the world origin
        return point.normalized * forceStrength;
    }
}
```

## Accessing Force Data From Your Own Script
```c#
// This Script will Output the force at its position to the Debug Log
public class ForceDetectorExample : MonoBehaviour
{
    // reads from
    // you MUST have this to get data
    // we will get it in Start/Awake
    private ForceManagerSO forceManagerSO;
    
    // Start is called before the first frame update
    private void Start()
    {
        // ForcesStaticMembers contains a refrence to the Scriptable Object we need!
        forceManagerSO = ForcesStaticMembers.forceManagerSO;

        // if you are using a rigidbody it is a good idea to turn off gravity for that object here
    }
    
    private void Update()
    {
        // we need to make sure forceManagerSO is not null
        if(forceManagerSO != null)
        {
            // ForceManagerSO has multiple functions you can use to get information about
            // forces at a given point in the scene. Learn more in the Documentation.
            // this function returns an array of force vectors for all of the types of force
            Vector3[] forceVectors = forceManagerSO.GetTotalForcesAtPoint(rb.position, layer);
            
            if (forceManagerSO != null)
            {
                if (enableForces)
                {
                    int? layer = null;
                    if (ignoreLayerMask) layer = gameObject.layer;
                    // ForceManagerSO can give us exclusively additive, exclusively weighted, or both
                    // The manager handles all the sorting and mixing and Force Producer stuff.
                    (ForceTypeSO, Vector3)[] forceVectors = forceManagerSO.GetTotalForcesAtPoint(rb.position, layer);
                    foreach((ForceTypeSO forceType, Vector3 vector) forceVector in forceVectors)
                    {
                        Debug.Log("Force Type:" + forceType);
                        Debug.Log("Force Vector:" + vector);
                    }
                }
            }
        }
    }
}
```