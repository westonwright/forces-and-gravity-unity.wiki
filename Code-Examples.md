
## Creating Your Own Force Producer

```c#
// This Force Producer will create a force in the 
// direction of a given point from the world origin

// must inherit from ForceProducer!
public class ForceProducerExample : ForceProducer
{
    // you can declare any custom variables or methods
    // consider adding some Gizmos to make it more clear what your ForceProducer is doing
    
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
    // set strength for weighted mixin
    // if strength is 0, the force will have no effect
    // if strength is 1, the force will completely saturate the weighted mixing
    // in other force producers, strength is determined by falloff
    public override Vector3 ForceVector(Vector3 point, out float strength)
    {
        strength = 1;
        // this would just move the point further from the world origin
        return point.normalized * forceStrength;
    }

    // returns the full gravity vector regardless of if the point is in the collider or not
    // not currently called by anything
    // will usually be the same calculation as function above but without strength
    public override Vector3 ForceVector(Vector3 point)
    {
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
            
            // ForcesStaticMembers also stores the count for how many types of forces there are
            // we want to loop through for each type of force
            for (int i = 0; i < ForcesStaticMembers.forceTypeCount; i++)
            {
                // ForceType is an enum with the default 4 force modes (Force, Acceleration, Impulse, VelocityChange)
                // as well as two additional types (Gravity, Generic) for use in scripts like there.
                // Gravity ordinarily would act idential to Acceleration but we might need the distinction for some acitons
                switch ((ForceType)i)
                {
                    case ForceType.Force:
                        Debug.Log("Force Vector: " + forceVectors[i]);
                        break;
                    case ForceType.Acceleration:
                        Debug.Log("Acceleration Vector: " + forceVectors[i]);
                        break;
                    case ForceType.Impulse:
                        Debug.Log("Impulse Vector: " + forceVectors[i]);
                        break;
                    case ForceType.VelocityChang:
                        Debug.Log("Velocity Change Vector: " + forceVectors[i]);
                        break;
                    case ForceType.Gravity:
                        Debug.Log("Gravity Vector: " + forceVectors[i]);
                        break;
                    case ForceType.Generic:
                        Debug.Log("Generic Vector: " + forceVectors[i]);
                        break;
                }
            }
            Debug.Log()
        }
    }
}
```