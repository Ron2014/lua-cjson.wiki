# require cjson.dll problem: The specified procedure could not be found

Original version of lua-cjson build a file called cjson.dll, when I require it in lua script, message shows 'The specified procedure could not be found'. 

Then I found the luaopen_xxx function has no LUA_API/LUALIB_API prefixion which descript the function has attribute dllexport when LUA_BUILD_AS_DLL and LUA_CORE/LUA_LIB work (see luaconf.h).

So I fork and change it. Add the LUA_API and macro switches in CMakeLists.txt.

Check the problem [here](https://stackoverflow.com/questions/55508395/lua-c-lib-windows-the-specified-procedure-could-not-be-found).