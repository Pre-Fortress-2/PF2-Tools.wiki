## Intro
So you're developing a Multiplayer Source Mod? You might want to check this out since it might save SM plugin makers from lots and lots of headaches!

By default, the Source SDK 2013 disables symbol names, causing all function names to not appear inside the .so

This is a problem because it makes getting the signatures of those functions MUCH more harder for plugin devs, but there is a very **VERY** simple solution

## Updating the .vpc files
Change **3 lines of code** in 3 `.vpc` script files
- ``vpc_scripts/source_linux_base_project.vpc``
- ``vpc_scripts/source_posix_base.vpc``
- ``client/<YOURMODNAME>/client_<YOURMODNAME>.vpc``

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
Next, locate your mod's `client_<YOURMODNAME>.vpc` and add the following line inside `$Compiler`
```
		$SymbolVisibility				"hidden"
```
So it should look something like
```
	$Compiler
	{
		$AdditionalIncludeDirectories	".\pf\vgui\main_menu;.\hl2;.\tf;.\tf\vgui;.\pf;.\pf\vgui;$SRCDIR\game\shared\Multiplayer;$SRCDIR\game\shared\tf;$SRCDIR\game\shared\pf;$BASE"
		$PreprocessorDefinitions		"$BASE;PF2;PF2_CLIENT;GLOWS_ENABLE;USE_INVENTORY;VOTING_ENABLED;"
		$SymbolVisibility				"hidden"
	}
```
This disables unneeded symbols for the client binaries.
## Finding the functions
Next step is to a function/object dump of the Linux server binaries

``objdump -d server.so > server.so.objdump``

You can find the function names inside the ``.objdump`` file

From here you can move onto [Making the gamedata file for your source mod using Auto-Sigscanninng](https://github.com/dangreene0/PF2-Tools/wiki/Making-the-gamedata-file-using-Automatic-Sigscanning-(linux))