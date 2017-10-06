Service Object can be used in local server wildly. For example, a mysql or mongodb connection.

The new Service Object class must be derived from the class `IServiceObj` which is defined in `src/serviceobj.h`. 

Note: It's not thread-safety.