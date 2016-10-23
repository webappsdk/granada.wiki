### Necessary:
- [C++ REST SDK](https://github.com/Microsoft/cpprestsdk): The C++ REST SDK is a Microsoft project for cloud-based client-server communication in native code using a modern asynchronous C++ API design. This project aims to help C++ developers connect to and interact with services.

### Optionals:
If you want to use Redis as storage system:
- If you decide to use Redis as data storage system, [Nekipelov redisclient C++ library](https://github.com/nekipelov/redisclient) is needed, and of course [Redis](http://redis.io).

If you want to embed JavaScript or use JavaScript based plug-ins in the server side:
- In the provided implementation plug-ins use JavaScript as scripting language, to interpret JavaScript Mozilla's JavaScript engine: Spider Monkey version 38 is required. What I would recommend is you build the Mozilla Spidermonkey. See this link to check how to do it: [Spidermonkey build documentation](https://developer.mozilla.org/en-US/docs/Mozilla/Projects/SpiderMonkey/Build_Documentation).
For the moment I have only tested *granada* with **Spider Monkey version 38**, so using newer versions and older versions will **NOT** work (99% sure) as the Spidermonkey lib evolves a lot in each release. So use version 38.