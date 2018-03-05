1. 继承该类有三个需要实现的类：  
## public abstract T create() throws Exception  
Creates an object instance, to be wrapped in a PooledObject.
This method must support concurrent, multi-threaded activation.

Returns:  
an instance to be served by the pool  
Throws:  
Exception - if there is a problem creating a new instance, this will be propagated to the code requesting an object.  


##  public abstract PooledObject<T> wrap(T obj)  
Wrap the provided instance with an implementation of PooledObject.  

Parameters:  
obj - the instance to wrap  
Returns:  
The provided instance, wrapped by a PooledObject  

##  public PooledObject<T> makeObject() throws Exception  
Description copied from interface: PooledObjectFactory  
Create an instance that can be served by the pool and wrap it in a PooledObject to be managed by the pool.  

Specified by:  
makeObject in interface PooledObjectFactory<T>  

Returns:  
a PooledObject wrapping an instance that can be served by the pool  

Throws:  
Exception - if there is a problem creating a new instance, this will be propagated to the code requesting an object.  


