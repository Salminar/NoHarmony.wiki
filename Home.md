## Introduction to NoHarmony
NoHarmony is a project to allow a easier way to Mount & Blade II : Bannerlord without having to use Harmony, or at least as little as possible.
NoHarmonyLoader is a C# class extending from Taleworld's `MBSubModuleBase` with three main goals : 
1. Makes it easier to call the right method in the right place the most efficient way possible without having to go through the process of recreating the file for each new mod,
2. Maintain full control from the mod developer on what NoHarmony does. It will makes life easier for those who wants fast and easy integration while allowing confirmed user to modify it as they please and enjoy built in control and logging features,
3. Maximize compatibility and code maintainability. Not using Harmony avoid locking module's method access or inheritance, while at the same time having most of the `MBSubModuleBase` code stored into a dedicated DLL makes updates simple when taleworld update their code. You simply have to update NoHarmony dll.

## Getting Started
* [How to use NoHarmony?](https://github.com/Salminar/NoHarmony/wiki/How-to-use-NoHarmony)
* [Config variables list](https://github.com/Salminar/NoHarmony/wiki/Config-variables-list)
* [Public methods details](https://github.com/Salminar/NoHarmony/wiki/Public-methods-documentation)
* ExampleSubModule

## More in depth
* Overriding SubModule methods
* Private and core methods details