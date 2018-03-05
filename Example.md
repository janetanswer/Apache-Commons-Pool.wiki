# 1. maven配置  
     <dependency>  
       <groupId>org.apache.commons</groupId>  
       <artifactId>commons-pool2</artifactId> 
       <version>2.5.0</version>
     </dependency>


# 2. 实现池对象工厂。
一般使用的是BasePooledObjectFactory，继承该类有三个需要实现的类： 
   
有时候，单用对池内所有对象一视同仁的对象池，并不能解决问题。例如，有时需要通过key来获取不同的对象，这样，就有可能取出不合用的对象的麻烦。当然，可以通过为每一组参数相同的同类对象建立一个单独的对象池来解决这个问题。但是，如果使用普通的ObjectPool来实施这个计策的话，因为普通的PooledObjectFactory只能生产出大批设置完全一致的对象，就需要为每一组参数相同的对象编写一个单独的PooledObjectFactory，工作量相当可观。这种时候就可以使用BaseKeyedPooledObjectFactory来替代BasePooledObjectFactory.    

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


##  其它方法
void activateObject(PooledObject<T> obj);//激活对象  
void passivateObject(PooledObject<T> obj);//钝化对象  
void destroyObject(PooledObject<T> obj);//销毁对象  


# 3. 创建池对象。  
在org.apache.commons.pool2.impl中预设了三个可以直接使用的对象池：GenericObjectPool、GenericKeyedObjectPool和SoftReferenceObjectPool。  

通常使用GenericObjectPool来创建对象池，如果是对象池是Keyed的，那么可以使用GenericKeyedObjectPool来创建对象池。这两个类都提供了丰富的配置选项。这两个对象池的特点是可以设置对象池中的对象特征，包括LIFO方式、最大空闲数、最小空闲数、是否有效性检查等等。两者的区别如前面所述，后者支持Keyed。  

而SoftReferenceObjectPool对象池，它利用一个java.util.ArrayList对象来保存对象池里的对象。不过它并不在对象池里直接保存对象本身，而是保存它们的“软引用”（Soft Reference）。这种对象池的特色是：可以保存任意多个对象，不会有容量已满的情况发生;在对象池已空的时候，调用它的borrowObject方法，会自动返回新创建的实例;可以在初始化同时，在池内预先创建一定量的对象;当内存不足的时候，池中的对象可以被Java虚拟机回收。  

