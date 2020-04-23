## A small tutorial

### Setting up the project
For the tutorial we will use Visual Studio 2019, after creating a new library class C# project you first need to add references to TaleWorld's game DLL by doing Project > Add references.
The DLLs you want to add are located in your (gamedir)\bin\Win64_Shipping_Client\ directory, while they are not all required to make NoHarmony work, it's smart to add them all as you might need them in your mod.

### Adding NoHarmony DLL
Now you should grab the latest NoHarmonyLoader.dll release on the github repository or the nuGet package and drop it in your project folder. It is adviced to not put it in the bin directory as VisualStudio might overwrite it at some point or get you stuck with wrong cash when you update it. So let's make a MyLib folder in the project and put the file you just downloaded in. Now you must add reference the same way you did with TW's DLL. Go into Project > Add references and add the NoHarmonyLoader.dll to the project. In the solution explorer check your Dependencies > Assemblys and make sure NoHarmonyLoader "Local copy" property is set to yes. Other taleworld's DLL should be set to no if you do not want everything copied in your bin file each time you compile.

### Making your SubModule
Now you must create your submodule file that will load your code in the game, you can give it whatever name you want as C# do not care about .cs names. Once it done, you must add the "using NoHarmony;" at the very top of the file to allow access to NoHarmony namespace and then create a class that extends NoHarmonyLoader.
![Tuto screenshot](https://raw.githubusercontent.com/wiki/Salminar/NoHarmony/images/TutoExtend.jpg)

Now you will see your class name is underlined with red, it's because the two abstract methods required for NoHarmony to work aren't implemented yet. You can add them to your class manually or using VS Alt+Enter to generate them automatically.
`public override void NoHarmonyInit(){}` and `public override void NoHarmonyLoad(){}`

### Setting up tasks

