As the release note indicates, the family of V1 will be obsolete soon. This page describes how to migration from V1 to V2.



## Explicit V1 Uninstallation


### Step 1: Uninstall Prig
Open the all `*.sln` that Prig V1 is installed in your environment, and execute the following command in the Package Manager Console: 
```powershell
PM> Uninstall-Package Prig
```


### Step 2: Reorganize `*.csproj`
Right click the target project in the Solution Explorer, and select `Unload Project`: 

[[Images/MIGRAT_tilde_1/01.UnloadProject.png]]

Right click the unloaded project, and select `Edit *.csproj`: 

[[Images/MIGRAT_tilde_1/02.EditXX.csproj.png]]

Remove all line that matches to the regular expression `(\.prig)|(urasandesu)`: 

[[Images/MIGRAT_tilde_1/03.RemoveV1Elements01.png]]

[[Images/MIGRAT_tilde_1/03.RemoveV1Elements02.png]]

Reload the project and save all. By modifying the `*.csproj` manually, you can continuously use the indirection settings in V2. Then, exit Visual Studio for now.



## V2 Installation
Execute the normal installation steps that are in [README](https://github.com/urasandesu/Prig/blob/master/README.md). If you executed the above steps, you can get the indirection settings that are same as used in V2.

In addition, if you use [a delegate that IndirectionDelegate is applied like this example](https://github.com/urasandesu/Prig.Samples/blob/7d9446e8f1c4b542b7055a5a6715cfbe0215b345/03.DefaultBehavior/DefaultBehaviorTest/JobManagerTest.cs#L35), add the namespace `Urasandesu.Prig.Delegates` like [this](https://github.com/urasandesu/Prig.Samples/blob/master/03.DefaultBehavior/DefaultBehaviorTest/JobManagerTest.cs#L6).

**NOTE:** Once you installed V2, we recommend you don't uninstall V1. Because V1 uninstall script will also remove the information that V2 needs. If you uninstall V1 after installing V2, you have to re-install V2.

**NOTE:** When choosing `PRIG` - `Register Prig (Needs Restarting)`, if you got the following error: 

[[Images/MIGRAT_tilde_1/04.NOTEErrorWhenPrigRegistration.jpg]]

any v1 old assemblies are probably remaining in the GAC. To remove them, please execute the following commands in Developer Command Prompt as Administrator: 
```dos
CMD C:\> gacutil /u "Urasandesu.NAnonym, Version=0.2.0.0, Culture=neutral, PublicKeyToken=ce9e95b04334d5fb, processorArchitecture=MSIL"
Microsoft (R) .NET Global Assembly Cache Utility.  Version 4.0.30319.33440
Copyright (c) Microsoft Corporation.  All rights reserved.

Number of assemblies uninstalled = 1
Number of failures = 0

CMD C:\> gacutil /u "Urasandesu.Prig.Framework, Version=0.1.0.0, Culture=neutral, PublicKeyToken=acabb3ef0ebf69ce, processorArchitecture=MSIL"
Microsoft (R) .NET Global Assembly Cache Utility.  Version 4.0.30319.33440
Copyright (c) Microsoft Corporation.  All rights reserved.

No assemblies found matching: Urasandesu.Prig.Framework, Version=0.1.0.0, Culture=neutral, PublicKeyToken=acabb3ef0ebf69ce, processorArchitecture=MSIL
Number of assemblies uninstalled = 1
Number of failures = 0

```



