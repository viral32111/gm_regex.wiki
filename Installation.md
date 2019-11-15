1. Download the [latest release](https://github.com/viral32111/gm_regex/releases) binary file for your operating system (`win32` for Windows, `osx` for MacOS and `linux` for Linux)
2. Rename the DLL prefix to match the realm you'll be using it on. (e.g. rename it to `gmsv_regex_win32.dll` if you're using it serverside on Windows, or `gmcl_regex_win32.dll` if you're using it clientside on Windows, etc.)
3. Navigate to your server's root directory (where srcds.exe, garrysmod, bin, etc. are)
4. Create a new folder inside `garrysmod/lua/` called `bin` if it doesn't already exist.
5. Place the renamed module (dll) into that folder.
6. Use the module in any Lua script by calling `require("regex")`.