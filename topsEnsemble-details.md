topsEnsemble is very similar to topsCallList. Whereas topsCallList is used to run a group of fevalables, topsEnsemble is designed to hold a group of objects. This allows it to execute batch functions using those objects OR methods of the objects it contains. When adding objects to a topsEnsemble, it is important that the objects all share a common property or method, which will allow topsEnsemble to access those values or run those methods on all the objects it contains. 

Note that this functionality could in theory also be achieved using a topsCallList since methods in Matlab can be called via `obj.method(...)` or `method(obj,...)`. However, using a topsEnsemble will be more convenient once you have many objects or common methods.

Initializing a topsEnsemble is straightforward as follows
```
myTopsEnsemble = topsEnsemble();
```

Objects can be added using the `addObjects()` method. Once  you have added your objects to the ensemble, you can automate object methods so that they will run automatically. Afterwards, calling the `run()` or `runBriefly()` function of topsEnsemble will automatically run such methods. See below for an example.

```
myObject = myObjectClass();
myTopsEnsemble.addObject(myObject);
myTopsEnsemble.automateObjectMethod('myMethod', @myObjectClass.method, {}, [], false);
myTopsEnsemble.run();
```
Note that in the example above `myObject.method` is a static method. Non-static methods do not need (and will not work with) a function handle including the object class. Instead, using `@method` will suffice due to the way Matlab methods work.

Below are details on various functions in topsEnsemble that may be useful.
# Functions
