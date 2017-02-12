When creating an object class implement either `IObject` or `ICollider`, depending if you want it to be a collider or not.  If you want the object class to be able to move implement `IDynamic` as well.

**If the object implements IDynamic set the isDynamic bool to true, if else false.**

To draw an update the object class, and make it collide if it is a collider, you need to add the object class to a scene.  To add the object class to a scene, create a scene <Link to how to create a scene> and call the `add(ObjectType)` method, i.e. `_AddCollider()_`