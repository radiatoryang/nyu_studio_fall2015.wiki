### you will be making something kind of like what Vlambeer did for "Nuclear Throne"... read this: http://www.vlambeer.com/2013/04/02/random-level-generation-in-wasteland-kings/

***

# STEP 1) make simple tile modules in Maya
Make sure you model on the grid so that objects align perfectly. 
- Hold [X] before moving a vertex / etc. to constrain to grid increments. 
- Hold [D] to edit a pivot point. Go to Modify >> Center Pivot to center the pivot.

### Make a wall module (5x5x5 cube)
- place pivot point at center of bottom face.

### Make a floor module (5x1x5 flat cube)
- place pivot point at center of top face.

# STEP 2) make modules into prefabs in Unity

Drag the wall and floor objects into a scene, then make them into prefabs by dragging them into the Project tab. The object names should now appear in blue in the Hierarchy tab.

# STEP 3) make a new script called "Pathmaker.cs", and translate this pseudocode into C# code:

<pre>
// put this on a small sphere, it will drop a "breadcrumb" trail of floor tiles
DECLARE CLASS MEMBER VARIABLES:
Declare a private integer called counter that starts at 0;
Declare a public Transform called floorPrefab, assign the prefab in inspector;
Declare a public Transform called pathmakerPrefab, assign the prefab in inspector;

UPDATE:
If counter is less than 50, then:
    Generate a random number from 0.0f to 1.0f;
    If random number is less than 0.25f, then rotate 90 degrees;
    ... Else if number is 0.25f-0.5f, then rotate -90 degrees;
    ... Else if number is 0.95f-1.0f, then instantiate a pathmakerPrefab clone at current position;

    Instantiate a floorPrefab clone at current position;
    Move forward (in local space) by 5 units;
    Increment counter;
Else:
    Destroy self;
// when you are done, save the cube as a prefab and test it
</pre>