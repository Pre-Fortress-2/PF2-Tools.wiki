if the mod you're playing has symbol names, you can take advantage of a neat sourcemod feature that automatically gets the sigs for you

heres an example

```
"Games"
{
  "cstrike"
  {
    "Signatures"
    {
      "RoundRespawn"
      {
        "library" "server"
        "windows" "\x56\x8B\xF1\x8B\x06\xFF\x90*\x04\x00\x00\x8B\x86*\x0D\x00"
        "linux"   "@_ZN9CCSPlayer12RoundRespawnEv"
      }
    }
  }
}
```

to get the function name you need to do

`objdump -d server.so > server.so.objdump`

and look for the function name you want inside of the objdump file with a text editor

once you find it copy its name, place an @ symbol before it, and put it in place of the signature

additional reading: https://wiki.alliedmods.net/SDKTools_(SourceMod_Scripting)