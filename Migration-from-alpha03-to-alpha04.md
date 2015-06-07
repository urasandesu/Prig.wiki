As the release note indicates, there is not compatibility between alpha03 and alpha04. Also, installation specification is changed, note that `choco upgrade` command can not be used. You have to migrate the `*.sln` by the following steps: 



## Explicit Alpha03 Uninstallation


### Step 1: Uninstall NUnitTestAdapterForPrig
Open the target `*.sln` that you want to migrate, and execute the following command in the Package Manager Console: 
```powershell
PM> Uninstall-Package NUnitTestAdapterForPrig
```


### Step 2: Uninstall Prig(NuGet part)
Continuously, execute the following command in the Package Manager Console: 
```powershell
PM> Uninstall-Package Prig
```


### Step 3: Reorganize `*.csproj`
Right click the target project in the Solution Explorer, and select `Unload Project`: 

[[Images/MIGRAT_tilde_1/01.UnloadProject.png]]

Right click the unloaded project, and select `Edit *.csproj`: 

[[Images/MIGRAT_tilde_1/02.EditXX.csproj.png]]

Remove all line that matches to the regular expression `(\.prig)|(urasandesu)`: 

[[Images/MIGRAT_tilde_1/03.RemoveAlpha03Elements01.png]]

[[Images/MIGRAT_tilde_1/03.RemoveAlpha03Elements02.png]]

Reload the project and save all. By modifying the `*.csproj` manually, you can continuously use the indirection settings in alpha04. Then, exit Visual Studio for now.


### Step 4: Uninstall Prig(Chocolatey part)
Run Developer Command Prompt for VS2013 as Administrator. To uninstall alpha03 completely, execute the following command: 
```dos
CMD C:\> choco uninstall prig -y -f
```



## Alpha04 Installation
Execute the normal installation steps that are in [README](https://github.com/urasandesu/Prig.V2Docs/blob/master/README.md). If you executed the above steps, you can get the indirection settings that are same as used in alpha03.

In addition, if you use [a delegate that IndirectionDelegate is applied like this example](https://github.com/urasandesu/Prig.Samples.V2/blob/7d9446e8f1c4b542b7055a5a6715cfbe0215b345/03.DefaultBehavior/DefaultBehaviorTest/JobManagerTest.cs#L35), add the namespace `Urasandesu.Prig.Delegates` like [this](https://github.com/urasandesu/Prig.Samples.V2/blob/master/03.DefaultBehavior/DefaultBehaviorTest/JobManagerTest.cs#L6).

