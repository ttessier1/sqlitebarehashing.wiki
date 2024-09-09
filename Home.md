Welcome to the sqlitebarehashing wiki!

Join me at https://discord.gg/KK6GvjxhAZ

To build, a version of sqlite3.lib that matches the bitness of the output library should be obtained from:
https://www.sqlite.org/ by either building from source, or using a prebuilt library.


Building should be able to be achieved with cmake if available:

cd into the main extracted folder and do a
cmake -B build -S .

followed by

cd build
cmake --build . --configure release --verbose

It is possible to configure different options in the CMakeLists.txt file for specific hashing function inclusion
and or large blob functionality although not all feature cases have been specifically tested as of September 07 2024.

There is a known bug related to the sqlite3ext.h inclusion method in framework.h.
Modify the "sqlite3ext.h" to <sqlite3ext.h> to get this to work and make sure the cmakefile has the appropriate include paths set.

The directory structure for sqlite in relation to the hashing main folder should look something like:
[some parent folder]\
sqlite\
     sqlite3.lib
     sqlite3.h
     sqlite3ext.h
sqlitebarehashing\
     barehashing\
       ...
     CmakeLists.txt

