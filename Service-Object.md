Service Object can be used in local server wildly. For example, a mysql or mongodb connection.

Service Object must be derived from the class `IServiceObj` which is defined in `%{openheap_codebase}/src/serviceobj.h`. 

Note: It's not thread-safety.