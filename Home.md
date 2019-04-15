The latest solution does not build, twenty of the forty-one projects have the same error message.
Error	NU1104	Unable to find project
...\submodules\TestTools is empty, so when visual studio looks for this e.g.
submodules\TestTools\IntelliTect.TestTools.Console\IntelliTect.TestTools.Console.csproj
it cannot find it. I still have my old download, which does compile but the folder 
structure is different so there is no testtools folder in the same relative location.
