Cache handlers are used to store and retrieve data.

Included in granada/cache/

Drivers implement CacheHandler interface, they give us an interface to manage data and store it in different supports. Originally used to store session data, but they can be used for other purposes.


**MapCacheDriver** : Stores data in a map in form of key-value pair.

**SharedMapCacheDriver**: Stores data in a map, is multi-thread safe and is done for being shared between all users, it stores data in form of sets of key-value pairs.

**RedisCacheDriver**: Stores data using Redis data structure server in form of key-value pair or sets of key-value pairs.


They have three basic methods:

- Read : Reads a value with the given key.

- Write: Save or update a key-value pair.

- Destroy: Destroys a key-value pair or a set of key-value pairs with the given name.


Code example:

    granada::cache::RedisCacheDriver redis_cache_driver;
    
    ////
    // Storing pairs
    ////
    
    // store value
    redis_cache_driver.Write("test","hello world!");
    
    // retrieve value
    std::string my_var = redis_cache_driver.Read("test");
    
    // At this point my_var is equal to "hello world!"
    
    
    ////
    // Storing sets
    ////
    
    // store value
    redis_cache_driver.Write("Set01","test","hello world!");
    
    // retrieve value
    std::string my_var = redis_cache_driver.Read("Set01","test");
    
    // At this point my_var is equal to "hello world!"
    
    // destroy key-value pair
    redis_cache_driver.Destroy("Set01","test");
    
    // destroy all set of key-value pairs
    redis_cache_driver.Destroy("Set01");



**Reference documentation**

[Cache Handler Reference Documentation](https://cookinapps.io/documents/granada/doc/html/classgranada_1_1cache_1_1CacheHandler.html)