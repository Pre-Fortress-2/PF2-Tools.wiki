## Intro
So you're developing a Multiplayer Source Mod? You might want to check this out since it might save SM plugin makers from lots and lots of headaches!

By default, the Source SDK 2013 disables symbol names, causing all function names to not appear inside the .so

This is a problem because it makes getting the signatures of those functions MUCH more harder for plugin devs, but there is a very **VERY** simple solution

## Updating the .vpc files
Change **2 lines of code** in 2 `.vpc` script files
- ``vpc_scripts/source_linux_base_project.vpc``
- ``vpc_scripts/source_posix_base.vpc``

Locate the lines that start with ``$SymbolVisibility`` and change *"hidden"* to **"default"** in **both** files

### From
```
$Compiler

	{
		
		$SymbolVisibility				"hidden" 		[$POSIX]

	}
```
### To
```
$Compiler

	{
		
		$SymbolVisibility				"default" 		[$POSIX]

	}
```

## Finding the functions
Next step is to a function/object dump of the Linux server binaries

``objdump -d server.so > server.so.objdump``

You can find the function names inside the ``.objdump`` file

From here you can move onto [Making the gamedata file for your source mod using Auto-Sigscanninng](https://github.com/dangreene0/PF2-Tools/wiki/Making-the-gamedata-file-using-Automatic-Sigscanning-(linux))