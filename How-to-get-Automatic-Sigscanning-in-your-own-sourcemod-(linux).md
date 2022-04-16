so you're developing a multiplayer sourcemod? you might want to check this out since it might save SM plugin makers from lots and lots of headaches

by default, the Source SDK 2013 disables symbol names, causing all function names to not appear inside the .so

this is a problem because it makes getting the signatures of those functions MUCH more harder for plugin devs, but there is a very **VERY** simple solution

change 2 lines of code in 2 vpc script files here

``vpc_scripts/source_linux_base_project.vpc`` and ``vpc_scripts/source_posix_base.vpc``

just find the lines that start with $SymbolVisibility and change "hidden" to "default"

there you go, now all thats needed for plugin devs to do is a little

``objdump -d server.so > server.so.objdump``

and find the function names inside the objdump file

ill explain more in [part 2](https://github.com/dangreene0/PF2-Tools/wiki/Making-the-gamedata-file-using-Automatic-Sigscanning-(linux)) where you actually make the gamedata file