### Necessary:
- [C++ REST SDK](https://github.com/Microsoft/cpprestsdk): The C++ REST SDK is a Microsoft project for cloud-based client-server communication in native code using a modern asynchronous C++ API design. This project aims to help C++ developers connect to and interact with services.

### Optionals:
If you want to use Redis as storage system:
- If you decide to use Redis as data storage system, [Nekipelov redisclient C++ library](https://github.com/nekipelov/redisclient) is needed, and of course [Redis](http://redis.io).

If you want to embed JavaScript or use JavaScript based plug-ins in the server side:
- In the provided implementation plug-ins use JavaScript as scripting language, to interpret JavaScript Mozilla's JavaScript engine: Spider Monkey version 38 is required. [Link to the build documentation](https://developer.mozilla.org/en-US/docs/Mozilla/Projects/SpiderMonkey/Build_Documentation)
