After you cloned plugin you may want to start using it functions as C++ API. 

To begin, you should open UE4 Project via code editor of your preference (Visual Studio .sln file for default). 

After that, you need to found project build.cs file.

Inside the file, you need line that will look something like that:
> PublicDependencyModuleNames.AddRange(new string[] { "Core", "CoreUObject", "Engine", "InputCore" });

You need to add "Sentry" module as your project dependency. That means your line should look like that:
> PublicDependencyModuleNames.AddRange(new string[] { "Core", "CoreUObject", "Engine", "InputCore", "Sentry" }); 
``` don't forget place comma before writing "Sentry" ```

After that, build your project and make sure everything is compiled ok. If its not, try to make a nice cup of tea before returning to PC and realizing that you forgot place comma that I just said you should. 