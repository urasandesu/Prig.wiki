As the release note indicates, you have to migrate explicitly to enable some bug fixes that are done at v2.3.2.



## Explicit v2.3.1 Uninstallation


### Step 1: Unregister Prig
From **empty** Visual Studio, select `PRIG` - `Unregister Prig (Needs Restarting)`.

[[Images/MIGRAT_tilde_2/01.UnregisterPrig.png]]


### Step 2: Reorganize `*.csproj`
Right click the target project in the Solution Explorer, and select `Unload Project`: 

[[Images/MIGRAT_tilde_2/01.UnloadProject.png]]

Right click the unloaded project, and select `Edit *.csproj`: 

[[Images/MIGRAT_tilde_2/02.EditXX.csproj.png]]

Remove all line that matches to the regular expression `(\.prig)|(urasandesu)`: 

[[Images/MIGRAT_tilde_2/03.RemovePrevVerElements01.png]]

[[Images/MIGRAT_tilde_2/03.RemovePrevVerElements02.png]]

Reload the project and save all.

**NOTE:** You can continuously use the Stub Settings File.

Then, exit Visual Studio for now.



## v2.3.2 Installation
Execute the normal installation steps that are in [README](https://github.com/urasandesu/Prig/blob/master/README.md).


