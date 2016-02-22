If you want to use Prig in AppVeyor, you have to perform the following steps: 

1. [Create Install Script](#create_install_script)
  1. [Install Prig through Chocolatey](#install_prig_through_chocolatey)
  2. [Identify Prig installed path and set working directory](#identify_prig_installed_path)
  3. [Register Prig](#register_prig)
  4. [Install default source](#install_default_source)
  5. [Revert working directory](#revert_working_directory)
2. [Create Build Script](#create_build_script)
  1. [Build normal solution](#build_normal_solution)
  2. [Build custom Indirection Delegate solution](#build_custom_indirection_delegate_solution)
3. [Create Test Script](#create_test_script)
  1. [Test normal solution](#test_normal_solution)
  2. [Test with another profiler](#test_with_another_profiler)

Now, let me explain the sample project on the AppVeyor [Prig.Samples](https://ci.appveyor.com/project/urasandesu/prig-samples) as an example.




## <a name="create_install_script"> Create Install Script
It becomes available that you create the install script by setting `Install script` to `PS` in `SETTINGS` - `Environment`. The whole script is the below: 
```powershell
# Install Prig through Chocolatey
cinst prig

# Identify Prig installed path and set working directory
$prigDlls = Resolve-Path ($env:USERPROFILE + '\AppData\Local\Microsoft\VisualStudio\*\Extensions\*\Prig.dll') | dir | sort LastWriteTime -Descending
Push-Location $prigDlls[0].DirectoryName
[System.Environment]::CurrentDirectory = $PWD

# Register Prig
& .\Register-Prig.ps1

# Install test runner as the source for processing with Prig
prig install "NUnit" -source 'C:\Tools\NUnit\bin'

# Revert working directory
Pop-Location
[System.Environment]::CurrentDirectory = $PWD
```

[[Images/APPVEY_tilde_1/01.InstallScript.png]]

Let me explain the detail for each processing.



### <a name="install_prig_through_chocolatey"> Install Prig through Chocolatey
Execute the following command to install Prig through Chocolatey: 
```powershell
cinst prig
```
You don't have to specify `-y` option because AppVeyor specifies it automatically.



### <a name="identify_prig_installed_path"> Identify Prig installed path and set working directory
Prig will be installed as VSIX. Normally, you install the rest from Visual Studio. However, in the AppVeyor, you have to do that in the console. At first, identify the directory that Prig was installed, and change the location to there: 
```powershell
$prigDlls = Resolve-Path ($env:USERPROFILE + '\AppData\Local\Microsoft\VisualStudio\*\Extensions\*\Prig.dll') | dir | sort LastWriteTime -Descending
Push-Location $prigDlls[0].DirectoryName
[System.Environment]::CurrentDirectory = $PWD
```




### <a name="register_prig"> Register Prig
Execute the following script to install the rest that are copying exe, registering environment variables and registering the profiler to registry and so on: 
```powershell
& .\Register-Prig.ps1
```



### <a name="install_default_source"> Install test runner as the source for processing with Prig
Register test runner as the source that is executed with Prig: 
```powershell
prig install "NUnit" -source 'C:\Tools\NUnit\bin'
```
For your information, the installed location of the test runners that are supported by AppVeyor is described [here](https://www.appveyor.com/docs/installed-software#testing).



### <a name="revert_working_directory"> Revert working directory
After installation is finished, revert the working directory: 
```powershell
Pop-Location
[System.Environment]::CurrentDirectory = $PWD
```




## <a name="create_build_script"> Create Build Script
It becomes available that you create the build script by setting `Build script` to `PS` in `SETTINGS` - `Build`. The whole script is the below(the descriptions that are same as other are snipped): 
```powershell
# Build normal solution
nuget restore '01.QuickTour\QuickTour.sln'
msbuild '01.QuickTour\QuickTour.sln'

...(snip)...

# Build custom Indirection Delegate solution
nuget restore '12.ThreeOrMoreOutRef\12.ThreeOrMoreOutRef.sln'
msbuild '12.ThreeOrMoreOutRef\12.ThreeOrMoreOutRef.sln' '/t:MyDelegates'
prig update All -delegate "$((dir .\12.ThreeOrMoreOutRef\MyDelegates\bin\Debug\MyDelegates.dll).FullName)"
msbuild '12.ThreeOrMoreOutRef\12.ThreeOrMoreOutRef.sln' '/t:ThreeOrMoreOutRef;ThreeOrMoreOutRefTest;UntestableLibrary'
```

[[Images/APPVEY_tilde_1/02.BuildScript.png]]

Let's look the point of each processing.

### <a name="build_normal_solution"> Build normal solution
In normal case, you just restore the NuGet packages and build the solution as [the help of AppVeyor explained](https://www.appveyor.com/docs/nuget#restoring-nuget-packages-before-build): 
```powershell
nuget restore '01.QuickTour\QuickTour.sln'
msbuild '01.QuickTour\QuickTour.sln'
```



### <a name="build_custom_indirection_delegate_solution"> Build custom Indirection Delegate solution
In the case using custom [Indirection Delegate](https://github.com/urasandesu/Prig/wiki/Cheat-Sheet#indirection_delegate) as [Replace Three or More out ref Parameter Method](https://github.com/urasandesu/Prig/wiki/Replace-Three-or-More-out-ref-Parameter-Method) explained, you must be careful: 
```powershell
nuget restore '12.ThreeOrMoreOutRef\12.ThreeOrMoreOutRef.sln'
msbuild '12.ThreeOrMoreOutRef\12.ThreeOrMoreOutRef.sln' '/t:MyDelegates'
prig update All -delegate "$((dir .\12.ThreeOrMoreOutRef\MyDelegates\bin\Debug\MyDelegates.dll).FullName)"
msbuild '12.ThreeOrMoreOutRef\12.ThreeOrMoreOutRef.sln' '/t:ThreeOrMoreOutRef;ThreeOrMoreOutRefTest;UntestableLibrary'
```
Restoring NuGet packages is same as the above, but you have to build only the project that contains custom [Indirection Delegate](https://github.com/urasandesu/Prig/wiki/Cheat-Sheet#indirection_delegate) next. Then, execute `prig update` command to install custom [Indirection Delegate](https://github.com/urasandesu/Prig/wiki/Cheat-Sheet#indirection_delegate). Finally, build the other projects.



## <a name="create_test_script"> Create Test Script
It becomes available that you create the test script by setting `Test script` to `PS` in `SETTINGS` - `Tests`. The whole script is the below(the descriptions that are same as other are snipped): 
```powershell
# Test normal solution
Push-Location "01.QuickTour\QuickTourTest\bin\Debug"
[System.Environment]::CurrentDirectory = $PWD
$env:URASANDESU_PRIG_CURRENT_DIRECTORY = $PWD
$env:URASANDESU_PRIG_TARGET_PROCESS_NAME = "nunit-agent"
prig run -process "C:\Tools\NUnit\bin\nunit-console.exe" -arguments "QuickTourTest.dll /domain=None /framework=v4.0"
$wc = New-Object 'System.Net.WebClient'
$wc.UploadFile("https://ci.appveyor.com/api/testresults/nunit/$($env:APPVEYOR_JOB_ID)", (Resolve-Path .\TestResult.xml))
Pop-Location
[System.Environment]::CurrentDirectory = $PWD

...(snip)...

# Test with another profiler
Push-Location "07.ProfilersChain"
[System.Environment]::CurrentDirectory = $PWD
prig install NUnit -source (Resolve-Path .\packages\NUnit.Runners.2.6.4\tools).Path
& .\runcoverages.ps1
$wc = New-Object 'System.Net.WebClient'
$wc.UploadFile("https://ci.appveyor.com/api/testresults/nunit/$($env:APPVEYOR_JOB_ID)", (Resolve-Path .\TestResult.xml))
Pop-Location
[System.Environment]::CurrentDirectory = $PWD

...(snip)...

```

[[Images/APPVEY_tilde_1/03.TestScript.png]]

Let's look the point of each processing.

### <a name="test_normal_solution"> Test normal solution
In the normal solution, at first, change the directory to the location that test target dll exists: 
```powershell
Push-Location "01.QuickTour\QuickTourTest\bin\Debug"
[System.Environment]::CurrentDirectory = $PWD
```

Next, set the working directory for Prig and the process name that Prig should attach. And, execute tests: 
```powershell
$env:URASANDESU_PRIG_CURRENT_DIRECTORY = $PWD
$env:URASANDESU_PRIG_TARGET_PROCESS_NAME = "nunit-agent"
prig run -process "C:\Tools\NUnit\bin\nunit-console.exe" -arguments "QuickTourTest.dll /domain=None /framework=v4.0"
```

Follow [AppVeyor help](https://www.appveyor.com/docs/running-tests#uploading-xml-test-results), push the test result: 
```powershell
$wc = New-Object 'System.Net.WebClient'
$wc.UploadFile("https://ci.appveyor.com/api/testresults/nunit/$($env:APPVEYOR_JOB_ID)", (Resolve-Path .\TestResult.xml))
```

Finally, revert the working directory: 
```powershell
Pop-Location
[System.Environment]::CurrentDirectory = $PWD
```



### <a name="test_with_another_profiler"> Test with another profiler
In the case that cooperates with another profiler as [Profilers Chain](https://github.com/urasandesu/Prig/wiki/Profilers-Chain) explained, you have already prepared a bat file, so you can execute it. Also change the working directory to the location that bat expects: 
```powershell
Push-Location "07.ProfilersChain"
[System.Environment]::CurrentDirectory = $PWD
```

Test runner is also restored independently, so you have to register as the source newly: 
```powershell
prig install NUnit -source (Resolve-Path .\packages\NUnit.Runners.2.6.4\tools).Path
```

Execute prepared bat file: 
```powershell
& .\runcoverages.ps1
```

In the end, same as the normal case, push the test results, and revert the working directory: 
```powershell
$wc = New-Object 'System.Net.WebClient'
$wc.UploadFile("https://ci.appveyor.com/api/testresults/nunit/$($env:APPVEYOR_JOB_ID)", (Resolve-Path .\TestResult.xml))
Pop-Location
[System.Environment]::CurrentDirectory = $PWD
```
