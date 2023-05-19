This page contains instructions on how to build assets for Outpost, assuming you're a developer.

1. Make sure you're on the "developer" Steam branch. Ask Jorge for the password.
2. Click this button to open your file browser to the game's install directory.
![image](https://github.com/BSVino/OutpostDocumentation/assets/815310/5beb525a-3cb3-4f7c-8730-3f5ac6523880)

2. Make a new .bat file called "build_assets.bat". In a file browser, you can right click -> "New" -> "Text Document" and rename it from "New Text Document.txt" to "build_assets.bat".( Note: If your file browser is hiding extensions then you may actually end up with a file called "build_assets.bat.txt" but it looks like a file called "build_assets.bat". Make sure you are not hiding extensions by clicking the View tab and making sure "File name extensions" is checked.)
3. The build_assets.bat file should contain the following:

`d:\git\outpost\art\build_content.py "C:\Program Files (x86)\Steam\steamapps\common\Outpost\igor.exe" "d:\git\outpost\art" "C:\Program Files (x86)\Steam\steamapps\common\Outpost"`

However, replace "`d:\git\outpost\art`" with the path to your version control art directory, and replace "`C:\Program Files (x86)\Steam\steamapps\common\Outpost`" with the address of your game's install directory (you opened the file browser to this path before).
4. Double click the batch file that you made. All assets will be built from the content in version control and written to the game's install directory.

Note: When you update your development Steam branch it may overwrite any local changes you have. Simply re-run your batch file to rebuild content.