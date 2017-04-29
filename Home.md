```c++
    std::cout << "Hello, Gre !" << std::endl;
```

GRE is a rendering-engine powered by a complex Resource and Asynchronous Event system , and a Plugin system. When 
creating a GRE application , one can provide only the plugins corresponding to the correct platform. 

A **Resource** is an object with capacity of handling events. It can do a lot more of things , like retaining 
custom properties , but its main behaviour is to be loaded or unloaded by a factory/manager couple , and handling 
and emitting events. 

A **ResourceHolder** is basically a pointer to the Resource object. The Holder will retain the object when using 
it , and will release it on destruction. It is also called a shared pointer. 

A **ResourceUser** is a pointer to the ReferenceCounter attached to the Resource object. It can create holders 
directly from this information. Creating a holder from a user is called a 'lock' operation , as when creating a 
holder , the object cannot be destroyed by another holder. 

**Notes** the ReferenceCounter is retained by the Holder , the User and also the Resource object. As so , a Holder
or a User can directly be created by providing the real Resource pointer , and it will be directly connected with
the other Holders by the ReferenceCounter. 

### First GRE program.

A GRE program should create a **ResourceManager** and release it at the end of the program , using those two 
functions as following : 

```c++
Gre::ResourceManagerHolder manager = ResourceManager::Create () ;

[...]

// The holder used should always be destroyed before calling ResourceManager::Destroy.
// This way , the Destroy() function can do its work properly.

manager.clear () ;
Gre::ResourceManager::Destroy () ;
```

