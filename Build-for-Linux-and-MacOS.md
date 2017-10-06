This is what I recommend:

**1- First build a Microsoft C++ REST SDK (Casablanca) project:**
(follow https://github.com/Microsoft/cpprestsdk/wiki/How-to-build-for-Linux)

Install all the needed build tools and libraries:

<pre>
sudo apt-get install g++ git make libboost-all-dev libssl-dev cmake
</pre>

Install SpiderMonkey dev library (for #include "jsapi.h")

Find the package:

<pre>
sudo apt list | grep libmozjs.*-dev
</pre>

Install it:

<pre>
sudo apt install libmozjs...
</pre>

clone casablanca repository:

<pre>
git clone https://github.com/Microsoft/cpprestsdk.git casablanca
</pre>

build the project:

<pre>
cd casablanca/Release
cmake .
make
</pre>

Now test that for example BlackJack example works executing:

<pre>
casablanca/Release/Binaries/blackjackserver
</pre>

and typing in your browser the URL:
http://localhost:34568/blackjack/dealer

If you can see a json, great! it works fine and you can continue, if something went wrong you have to make this step work before continuing.

you may have more information about this first step here: https://github.com/Microsoft/cpprestsdk/wiki

**2 - Integrating granada to C++ REST SDK:**
In the *granada* project you can find a *Release* folder. This *Release* folder contains an *include* folder, an *src* folder and a *samples* folder (**like in your already built C++ REST SDK project!**) inside each one you will find a *granada* folder. You need to link or put these granada folders respectively in the *include*, the *src* and the *samples* folder of your C++ REST SDK project.

so you now should have:
casablanca/Release/include/granada
casablanca/Release/src/granada
casablanca/Release/samples/granada

In each of these folders you should have other folders and files. And in samples/granada a CMakeLists.txt file.

I recommend your casablanca/Release/samples/granada/CMakeLists.txt look like this for the moment:

<pre>
set(GRANADA_SOURCE_DIR "${CMAKE_SOURCE_DIR}/src/granada")
add_subdirectory(sessions-get-and-post)
#add_subdirectory(sessions-login-and-cart)
#add_subdirectory(oauth2-server)
#add_subdirectory(plugin-server)
</pre>

(I have commented 3 of the 4 examples, so you first build the project with only one and easy example that does not require ANY extra libraries to work)

After that, include this line in the bottom of the casablanca/Release/CMakeLists.txt:

<pre>
add_subdirectory(samples/granada)
</pre>

These CMakeLIsts file should look to something like this: https://github.com/webappsdk/granada/blob/master/Release/CMakeLists.txt

Now build the project again:

<pre>
cd casablanca/Release
cmake .
make
</pre>

if everything is OK now you should have your executable created:
casablanca/Release/samples/granada/sessions-get-and-post/sessions-get-and-post

execute it and type http://localhost:80/ in your browser, you should see something like:

LOG:
---------------- Testing POST, session token in JSON ----------------
Session opened with token = XkrwFtQkCiCRC8uHJj2MIGQMUEnPYYLyO3pTWsPzlCy46JTPPix5ylyMvhY04YnO
Store value related to session = 
Retrieve value related to session = 
-------------- END Testing POST, session token in JSON --------------
---------------- Testing GET, session token in Query string ----------------
Session opened with token = S70Anug0wOR2IK0igP4ybZdCXH3OYbUW9NWEdPRw5lH5i0Qd5mShpud8tkcyvIW8
Store value related to session = testvalue!
Retrieve value related to session = testvalue!
-------------- END Testing GET, session token in Query string --------------

That's it.
Now you can de-comment others examples in casablanca/Release/samples/granada/CMakeLists.txt

