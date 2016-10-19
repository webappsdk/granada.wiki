

## Index

- [Introduction](#introduction)
- [Reference documentation](#reference-documentation)
- [Examples](#examples)
	- [application](#application)
	- [file](#file)
	- [json](#json)
	- [memory](#memory)
	- [string](#string)
	- [time](#time)
	- [vector](#vector)

## Introduction

Utils are a collection of classes and functions useful to work with properties, files, strings, json, vector, time and memory.

This functions are grouped in the namespace granada::util

- granada::util::application: Collection of functions and classes related to application properties such as the application configuration properties and the application paths.

- granada::util::file: Collection of functions to get file data, read and parse file content. Contains also a PropertyFile class, to read and parse properties into an unordered_map.

- granada::util::json: Collection of functions to extract data from jsons. jsons are of type web::json::value of C++ REST SDK library.

- granada::util::memory: Contains a make_unique function to create unique pointers of a type. Note this function is already included in C++14 as std::make_unique.

- granada::util::string: Functions for string manipulation such as replace, trim, split, parse to json or to upper or lowercase strings.

- granada::util::time: Functions to parse strings to time and viceversa, to get time in milliseconds, to calculate the span between two times, to check timeouts or to sleep n seconds or milliseconds.

- granada::util::vector: Contains a function to stringify a vector of strings.

## Reference documentation

[granada::util documentation](https://cookinapps.io/documents/granada/doc/html/namespacegranada_1_1util.html)

## Examples


### application

<pre>
#include "granada/util/application.h"

// get the path where the application executable is.
const std::string& application_path = granada::util::application::get_selfpath();

// get an application configuration property.
// the file containing the properties and their values
// is in the same directory as the executable and
// is named server.conf.
const std::string& adress = granada::util::application::GetProperty("adress");
const std::string& port = granada::util::application::GetProperty("port");

// Homogenize a given path in the form of string to a format like: /path/to/directory
const std::string& formatted_directory_path = granada::util::application::FormatDirectoryPath("path/to/directory/");
</pre>

### file

<pre>
#include "granada/util/file.h"

// get file extension with a given file name
const std::string& extension = granada::util::file::GetExtension("/path/to/file.js");

// retrieve file content as a string:
std::string content = granada::util::file::ContentAsString("/path/to/file.js");

// retrieve file content as a json
#include "cpprest/json.h"
const web::json::value& json = granada::util::file::ContentAsJSON("/path/to/file.json");

// retrieve a file content as a string but replacing values.

// using a deque of pairs to store values to replace
#include &lt;deque&gt;
std::deque&lt;std::pair&lt;std::string,std::string&gt;&gt; values;
values.push_back(std::make_pair("id", "1325487"));
std::string content = granada::util::file::Replace("/path/to/file.js",values);
// this will replace all the {{id}} in file.js by 1325487

// another example:
std::string content = granada::util::file::Replace("/path/to/file.js",values,"$","$");
// this code will replace all the $id$ in file.js by 1325487

// using an unordered_map to store values to replace.
#include &lt;unordered_map&gt;
std::unordered_map&lt;std::string,std::string&gt; values;
values.insert["id"] = "1325487";
//...
</pre>

**Working with property files**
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

Getting a property:

    granada::util::file::PropertyFile property_file("/path/to/property-file.conf");
    const std::string& root_path = property_file.GetProperty("root_path");

### json

<pre>
// Parse a JSON value into a string, if the JSON value
// is not a string, returns an empty string.
web::json::value json = web::json::value::object();
json["id"] = web::json::value::string("1325487");
const std::string& str = granada::util::json::as_string(json);
// same as:
// str = "{\"id\":\"1325487\"}";

// Parse a JSON value field into a string, if the JSON value field
// is not a string, returns an empty string.
const std::string& id = granada::util::json::as_string(json,"id");

// Parse a JSON value field into a JSON object, if the JSON value field
// is not a JSON object, returns an empty JSON object.
web::json::value name = web::json::value::object();
name["first"] = web::json::value::string("John");
name["last"] = web::json::value::string("Doe");
json["name"] = name;
const web::json::value& name_json = granada::util::json::as_object(json,"name");
// name_json = {"first":"John","last":"Doe"}

// Parse a JSON value field into a JSON array, if the JSON value field
// is not a JSON array, returns an empty JSON array.
web::json::value friends = web::json::value::array(4);
friends[0] = web::json::value::string("Jack");
friends[1] = web::json::value::string("Charles");
friends[2] = web::json::value::string("Adolf");
friends[3] = web::json::value::string("Donald");
const web::json::value& john_doe_friends = granada::util::json::as_array(json,"friends");
// friends = ["Jack","Charles","Adolf","Donald"]

// Returns the first element of a JSON object or a JSON array.
// If there is no first element returns a null json value.
const web::json::value& first_friend = granada::util::json::first(granada::util::json::as_array(json,"friends"));
if (first_friend.is_string()){
	std::cout &lt;&lt; "first_friend => " &lt;&lt; first_friend.as_string() &lt;&lt; "\n";
}
// first_friend => Jack;
</pre>

### memory

<pre>
// Returns a unique pointer of a type. This is part of std in C++14.
std::unique_ptr<granada::http::session::Session> session = granada::util::memory::make_unique<granada::http::session::RedisSession>(http_request,http_response);
</pre>

### string

<pre>
// trim, ltrim and rtrim
std::string str = "     hello world !!!    ";

granada::util::string::trim(str);
// str = "hello world !!!";

str = "     hello world !!!    ";
granada::util::string::ltrim(str);
// str = "hello world !!!    ";

str ="     hello world !!!    ";
granada::util::string::rtrim(str);
// str = "     hello world !!!";

// spliting a string into a vector of strings:
std::vector<std::string> elems;
const std::string& str = "apple,orange,pear,pomegranate";
granada::util::string::split(str, ',', elems);
for (auto it = elems.begin; it != elems.end(); ++it){
	std::cout &lt;&lt; *it &lt;&lt; "\n";
}
// apple
// orange
// pear
// pomegranate

// to upper and to lower:
str = "hello world";
granada::util::string::to_upper(str); // HELLO WORLD
granada::util::string::to_lower(str); // hello world

// replace is the same as for granada::util::file::replace, we can use
// deque or unordered_map to store the values to replace.
std::string content = granada::util::file::Replace(str,values);
std::string content = granada::util::file::Replace(str,values,"$","$");

// Parse a string to a JSON,
// if conversion fails, convert it to an empty JSON object.
const web::json::value& json = granada::util::string::to_json("{\"id\":\"1325487\"}");

// Checking if a given string can be parsed to a json:
const std::string str = granada::util::string::to_json("{\"id\":\"1325487\"}");
// str = "{\"id\":\"1325487\"}"

</pre>

### time

<pre>
// stringify and parse
std::string t_str = granada::util::time::stringify(std::time(nullptr));
std::time_t t = granada::util::time::parse(t_str);

// check if timeout:
if (granada::util::time::is_timedout(t,30)){
	// more than 30 seconds have passed since time t.
}

// get time in milliseconds
int t2 = granada::util::time::get_milliseconds();

// get the span in milliseconds between the current time and
// a given time in milliseconds.
int span = granada::util::time::get_milliseconds_span(t2);

// sleep methods:
sleep_seconds(30); // sleep 30 seconds.
sleep_milliseconds(1000) // sleep 1 second.
</pre>

### vector

<pre>
// Convert a vector of strings into a string of elements separated by given delimiter.
std::vector<std::string> elems;
const std::string& str = "apple,orange,pear,pomegranate";
granada::util::string::split(str, ',', elems);
const std::string& str_2 = granada::util::vector::stringify(elems,"&");
// str_2 = "apple&orange&pear&pomegranate";
</pre>