When creating an object make a class and inherit an `Object`, `ColliderObject`, or any other [object type](https://github.com/Cyanage/StandardCollision/wiki/List-of-object-types) depending on what you want it to be able to do.  If you want the object class to be able to move, implement the `IDynamic` interface.

**If the object implements IDynamic make sure to set the isDynamic bool to true, if else false.**

To draw an update the object class...