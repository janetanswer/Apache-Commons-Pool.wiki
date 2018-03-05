# 1. maven配置  
     <dependency>  
       <groupId>org.apache.commons</groupId>  
       <artifactId>commons-pool2</artifactId> 
       <version>2.5.0</version>
     </dependency>


# 2. 实现池对象工厂。
BasePooledObjectFactory，继承该类有三个需要实现的类：  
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

##  其它方法
void activateObject(PooledObject<T> obj);//激活对象  
void passivateObject(PooledObject<T> obj);//钝化对象  
void destroyObject(PooledObject<T> obj);//销毁对象  


