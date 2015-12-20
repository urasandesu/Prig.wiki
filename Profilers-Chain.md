The meaning of Profilers Chain is the feature that profilers are linked together and are run. By the way, the name of "Profilers Chain", I called it arbitrarily, so it might have real name. I'll be waiting for anyone's suggestion about that :kissing_heart:

You may think that "Are there any situation that links profilers together?". In the .NET Framework, there is a timing modifying IL dynamically, but it is only one, the JIT that is provided by Profiling API. Therefore, the development tools - embedding a certain measuring instrument or framework when a program is run - inevitably gather for purpose of it. To detect its memory leak, to measure its performance, to help its debugging by trace log insertion, to actualize Edit and Continue by embed script, and so on.

Problem comes by a combination of them. By the design of Profiling API, the profilers that can attach to a process are chosen only one automatically. For example, if you use any mocking tools - my Prig, [Microsoft Fakes](http://msdn.microsoft.com/en-us/library/hh549175.aspx), [Typemock Isolator](http://www.typemock.com/isolator-product-page), [Telerik JustMock](http://www.telerik.com/products/mocking.aspx), and so on - which based on Profiling API in combination with any coverage measurement tools - [NCover](http://www.ncover.com/), [OpenCover](https://github.com/OpenCover/opencover), [JetBrains dotCover](http://www.jetbrains.com/dotcover/), and so on - which also based on Profiling API, you probably fall into the problem of "I can use Test Double, but I can't measure the code coverage :cry: " or "I can measure the code coverage, but I can't use Test Double :cry: ".

[[Images/Profilers-Chain/02.Profilers-Chain-not-supported.png]]

For this reason, if you'll create something based on Profiling API, I recommended that you consider whether the feature which transparently calls I/F for the API if any tools using the API has already attached is necessary or not.

[[Images/Profilers-Chain/03.Profilers-Chain-supported.png]]

Of course Prig supports this feature because I promote Prig as open source alternative to [Microsoft Fakes](http://msdn.microsoft.com/en-us/library/hh549175.aspx) :smirk: Let me introduce an example to use Prig in combination with the OSS coverage measurement tool [OpenCover](https://github.com/OpenCover/opencover) against `IsTodayHoliday` example in [Generics](https://github.com/urasandesu/Prig/wiki/Generics).

At first, install NUnit runner as a target package of Prig. Execute the follows command in the Package Manager Console: 
```powershell
PM> prig install NUnit -source (Resolve-Path .\packages\NUnit.Runners.2.6.4\tools).Path
```

I can do-nothing about the many arguments for [OpenCover](https://github.com/OpenCover/opencover), but you might understand a bit easier by making `runtests.bat` as [this article](http://www.codeproject.com/Articles/677691/Getting-code-coverage-from-your-NET-testing-using): 
```dos
prig run -process ".\packages\nunit.Runners.2.6.4\tools\nunit-console.exe" -arguments ".\ProfilersChainTest\bin\Debug\ProfilersChainTest.dll /domain=None /framework=v4.0"
```

**NOTE:** To enable this feature, you have to register the OpenCover profiler using regsvr32 utility. For details, please see [their Wiki](https://github.com/OpenCover/opencover/wiki/Usage).

Prig requires some environment variables to attach such nested program. In addition, we can't read the result of [OpenCover](https://github.com/OpenCover/opencover) directly, so we usually use [ReportGenerator](https://reportgenerator.codeplex.com/) and format it. Therefore, I recommend to gather the above steps to the script `runcoverages.ps1` as follows: 
```powershell
# Set working directory for Prig.
$env:URASANDESU_PRIG_CURRENT_DIRECTORY = (Resolve-Path .\ProfilersChainTest\bin\Debug).Path

# Set the target process name that Prig should attach.
$env:URASANDESU_PRIG_TARGET_PROCESS_NAME = "nunit-agent"

# Run tests with OpenCover.
& .\packages\OpenCover.4.5.3723\OpenCover.Console.exe -target:runtests.bat -filter:+[ProfilersChain]*

# Format the result by ReportGenerator.
& .\packages\ReportGenerator.2.1.4.0\ReportGenerator.exe  -reports:results.xml -targetdir:coverage
```

Then, let's run it from the Package Manager Console: 
```powershell
PM>  & .\runcoverages.ps1
Executing: C:\Users\User\Prig.Samples\07.ProfilersChain\runtests.bat

C:\Users\User\Prig.Samples\07.ProfilersChain>prig run -process ".\packages\nunit.Runners.2.6.4\tools\nunit-console.exe" -arguments ".\ProfilersChainTest\bin\Debug\ProfilersChainTest.dll /domain=None /framew
ork=v4.0" 
NUnit-Console version 2.6.4.14350
Copyright (C) 2002-2012 Charlie Poole.
Copyright (C) 2002-2004 James W. Newkirk, Michael C. Two, Alexei A. Vorontsov.
Copyright (C) 2000-2002 Philip Craig.
All Rights Reserved.

Runtime Environment - 
   OS Version: Microsoft Windows NT 6.2.9200.0
  CLR Version: 2.0.50727.8009 ( Net 3.5 )

ProcessModel: Default    DomainUsage: None
Execution Runtime: v4.0
........................
Tests run: 24, Errors: 0, Failures: 0, Inconclusive: 0, Time: 4.054704275785 seconds
  Not run: 0, Invalid: 0, Ignored: 0, Skipped: 0

Committing...
Visited Classes 1 of 1 (100)
Visited Methods 1 of 1 (100)
Visited Points 13 of 13 (100)
Visited Branches 25 of 25 (100)

==== Alternative Results (includes all methods including those without corresponding source) ====
Alternative Visited Classes 1 of 1 (100)
Alternative Visited Methods 1 of 1 (100)
Loading report 'C:\Users\User\Prig.Samples\07.ProfilersChain\results.xml'
 Preprocessing report
 Initiating parser for OpenCover
  Current Assembly: ProfilersChain
Initializing report builders for report types: Html
Analyzing 1 classes
 Creating report 1/1 (Assembly: ProfilersChain, Class: ProfilersChain.LifeInfo)
 Creating summary
Report generation took 0.6 seconds
PM>  

```

The latest results are the below:

<a href="https://github.com/urasandesu/Prig/wiki/Images/Profilers-Chain/04-1.Coverage-Result-Summary.png"><img src="https://github.com/urasandesu/Prig/wiki/Images/Profilers-Chain/04-1.Coverage-Result-Summary.png" height="70%" width="70%" /></a>

<a href="https://github.com/urasandesu/Prig/wiki/Images/Profilers-Chain/04-2.Coverage-Result-Detail.png"><img src="https://github.com/urasandesu/Prig/wiki/Images/Profilers-Chain/04-2.Coverage-Result-Detail.png" height="70%" width="70%" /></a>

You was able to confirm to get C0/C1 coverage 100%! You can perform refactoring without any hesitations. You can modify it to the code that has easy maintainability whatever you want! Woo-Hoo!!! :dancers:

By the way, I'm lamenting that this feature was excluded when [Microsoft Fakes](http://msdn.microsoft.com/en-us/library/hh549175.aspx) was equipped standardly in Visual Studio, because [it was equipped](http://www.ncover.com/forum/show_topic/1191) in the era of previous product [Moles](http://research.microsoft.com/en-us/projects/moles/). I can understand that Microsoft want to impound customers by own products, but... :imp:
