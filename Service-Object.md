Service Object can be used in local server widely and cross http sessions, for example, a mysql connection.

Service Object must be derived from the class `IServiceObj` which is defined in `%{niuhttpd_codebase}/src/serviceobj.h`. 

Note: It's not thread-safety.