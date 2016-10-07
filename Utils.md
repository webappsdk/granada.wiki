Utils are a collection of classes and functions to work with properties, files and strings.

Included in /granada/util/


Working with property files
------------
Property files are used for storing the properties that will help us to configure our objects, for example they contain the address and port where the server is going to listen, the session configuration, database connection properties etc.

Example of configuration file:

    # server address, will be http://localhost by default
    address=http://localhost
    # port default will be 80
    port=80
    # path extra uri path, will be empty by default, example: http://localhost:80/extrauripath
    
    # Path of the directory containing the website files if it is not set or it doesn't exist,  ./www/ path will be taken, if this does not exist ./ will be taken.
    # For relative paths use ./name_of_directory
    root_path=www
    default_files=["index.html","index.htm"]
    error_paths={"404":"404/"}
    
    # timeout
    # time that has to pass since the last session use until
    # the session is removed in seconds.
    # 1 day = 86400
    # -1 = never
    session_timeout=86400
    session_clean_frequency=3600
    session_clean_extra_timeout=0

Comments are declared with a # at the beginning of the line.
Properties are declared with a key and value separated by an = character.

**Code example:**

    granada::util::file::PropertyFile property_file("/path/to/property-file.conf");
    std::string root_path = property_file.GetProperty("root_path");

In the provided examples you will see that there is one "server.conf" file for configuring the application server.

[Property file Reference Documentation](https://cookinapps.io/documents/granada/doc/html/classgranada_1_1util_1_1file_1_1_property_file.html)

String utils
------------
Utils for trim and split strings.

[String Utils Reference Documentation](https://cookinapps.io/documents/granada/doc/html/namespacegranada_1_1util_1_1string.html)

Vector utils
------------
[Vector Utils Reference Documentation](https://cookinapps.io/documents/granada/doc/html/namespacegranada_1_1util_1_1vector.html)
