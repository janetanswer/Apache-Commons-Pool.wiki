* Class BasePooledObjectFactory<T>：  
A base implementation of PoolableObjectFactory.继承自PoolableObjectFactory。   
All operations defined here are essentially no-op's.  
This class is immutable, and therefore thread-safe.线程安全。  

* Class GenericObjectPool<T>

A configurable ObjectPool implementation.一个可配置的ObjectPool接口的实现。  
When coupled with the appropriate PooledObjectFactory, GenericObjectPool provides robust pooling functionality for arbitrary objects.当和合适的PooledObjectFactory一起配合的时候，GenericObjectPool可以为任意对象提供健壮的池功能。  

Optionally, one may configure the pool to examine and possibly evict objects as they sit idle in the pool and to ensure that a minimum number of idle objects are available. This is performed by an "idle object eviction" thread, which runs asynchronously. Caution should be used when configuring this optional feature. Eviction runs contend with client threads for access to objects in the pool, so if they run too frequently performance issues may result.可以配置池去检查并停止一些空闲的对象。但太频繁的监测会影响性能。  

The pool can also be configured to detect and remove "abandoned" objects, i.e. objects that have been checked out of the pool but neither used nor returned before the configured removeAbandonedTimeout. Abandoned object removal can be configured to happen when borrowObject is invoked and the pool is close to starvation, or it can be executed by the idle object evictor, or both. If pooled objects implement the TrackedUse interface, their last use will be queried using the getLastUsed method on that interface; otherwise abandonment is determined by how long an object has been checked out from the pool.也可以配置池去检查并移除一些废弃的对象。例如，一些对象已经被检查出了池，不过它们既没有被使用，也没有返回。‘废弃对象移除’可以配置用于对象被借出的时候和池里几乎没有可用对象的时候，也可以用于闲职对象被移除的时候，或者两者都发生的时候。如果池中的对象实现了TrackedUse接口，他们的最后一次使用就需要使用这个接口getLastUsed 方法；此外放弃是由这个对象被移除池子的时间决定的

Implementation note: To prevent possible deadlocks, care has been taken to ensure that no call to a factory method will occur within a synchronization block. See POOL-125 and DBCP-44 for more information.提示：为了避免可能出现的死锁  

This class is intended to be thread-safe.这个类要做成线程安全的

* Class BaseGenericObjectPool<T>