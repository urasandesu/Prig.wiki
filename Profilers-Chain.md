The meaning of Profilers Chain is the feature that profilers are linked together and are run. By the way, the name of "Profilers Chain", I called it arbitrarily, so it might have real name. I'll be waiting for anyone's suggestion about that ;)

You may think that "Are there any situation that links profilers together?". In the .NET Framework, there is a timing modifying IL dynamically, but it is only one, the JIT that is provided by Profiling API. Therefore, the development tools - embedding a certain measuring instrument or framework when a program is run - inevitably gather for purpose of it. To detect its memory leak, to measure its performance, to help its debugging by trace log insertion, to actualize Edit and Continue by embed script, and so on.

Problem comes by a combination of them. By the design of Profiling API, the profilers that can attach to a process are chosen only one automatically. For example, if you use any mocking tools - my Prig, [Microsoft Fakes](http://msdn.microsoft.com/en-us/library/hh549175.aspx), [Typemock Isolator](http://www.typemock.com/isolator-product-page), [Telerik JustMock](http://www.telerik.com/products/mocking.aspx), and so on - which based on Profiling API in combination with any coverage measurement tools - [NCover](http://www.ncover.com/), [OpenCover](https://github.com/OpenCover/opencover), [JetBrains dotCover](http://www.jetbrains.com/dotcover/), and so on - which also based on Profiling API, you probably fall into the problem of "I can use Test Double, but I can't measure the code coverage :( " or "I can measure the code coverage, but I can't use Test Double :'( ".

[[Images/Profilers-Chain/02.Profilers-Chain-not-supported.png]]

For this reason, if you'll create something based on Profiling API, I recommended that you consider whether the feature which transparently calls I/F for the API if any tools using the API has already attached is necessary or not.

[[Images/Profilers-Chain/03.Profilers-Chain-supported.png]]

Of course Prig supports this feature because I promote Prig as open source alternative to [Microsoft Fakes](http://msdn.microsoft.com/en-us/library/hh549175.aspx) ;) Let me introduce an example to use Prig in combination with the OSS coverage measurement tool [OpenCover](https://github.com/OpenCover/opencover) against previous `IsTodayHoliday` example in [Generics](https://github.com/urasandesu/Prig.V2Docs/wiki/Generics). I can do-nothing about too many arguments, but you might understand a bit easier by making *.bat as [this article](http://www.codeproject.com/Articles/677691/Getting-code-coverage-from-your-NET-testing-using): 
```dos
"..\..\..\..\Release\x86\prig.exe" run -process "C:\Program Files (x86)\NUnit 2.6.3\bin\nunit-console-x86.exe" -arguments "Test.program1.dll /domain=None"
```

Then, let's run it: 
```dos
CMD x86>cd
C:\Prig\Test.program1\bin\Debug(.NET 3.5)\x86

CMD x86>"%LOCALAPPDATA%\Apps\OpenCover\OpenCover.Console.exe" -target:runtests.bat -filter:+[program1]*
Executing: C:\Prig\Test.program1\bin\Debug(.NET 3.5)\x86\runtests.bat

CMD x86>"..\..\..\..\Release\x86\prig.exe" run -process "C:\Program Files (x86)\NUnit 2.6.3\bin\nunit-console-x86.exe" -arguments "Test.program1.dll /domain=None"
NUnit-Console version 2.6.3.13283
Copyright (C) 2002-2012 Charlie Poole.
Copyright (C) 2002-2004 James W. Newkirk, Michael C. Two, Alexei A. Vorontsov.
Copyright (C) 2000-2002 Philip Craig.
All Rights Reserved.

Runtime Environment -
   OS Version: Microsoft Windows NT 6.2.9200.0
  CLR Version: 2.0.50727.8009 ( Net 3.5 )

ProcessModel: Default    DomainUsage: None
Execution Runtime: net-3.5
.........................................................................................
Tests run: 89, Errors: 0, Failures: 0, Inconclusive: 0, Time: 5.13760782104557 seconds
  Not run: 0, Invalid: 0, Ignored: 0, Skipped: 0

Committing...
Visited Classes 12 of 13 (92.31)
Visited Methods 26 of 32 (81.25)
Visited Points 141 of 180 (78.33)
Visited Branches 86 of 104 (82.69)

==== Alternative Results (includes all methods including those without corresponding source) ====
Alternative Visited Classes 12 of 13 (92.31)
Alternative Visited Methods 45 of 53 (84.91)

CMD x86>

```

It becomes as follows by organizing with [ReportGenerator](https://reportgenerator.codeplex.com/): 

<a href="https://github.com/urasandesu/Prig.V2Docs/wiki/Images/Profilers-Chain/04-1.Coverage-Result-Summary.png"><img src="https://github.com/urasandesu/Prig.V2Docs/wiki/Images/Profilers-Chain/04-1.Coverage-Result-Summary.png" height="70%" width="70%" /></a>

<a href="https://github.com/urasandesu/Prig.V2Docs/wiki/Images/Profilers-Chain/04-2.Coverage-Result-Detail.png"><img src="https://github.com/urasandesu/Prig.V2Docs/wiki/Images/Profilers-Chain/04-2.Coverage-Result-Detail.png" height="70%" width="70%" /></a>

You was able to confirm to get C0/C1 coverage 100%! You can perform refactoring without any hesitations. You can modify it to the code that has easy maintainability whatever you want! Woo-Hoo!!! :D  
By the way, I'm lamenting that this feature was excluded when [Microsoft Fakes](http://msdn.microsoft.com/en-us/library/hh549175.aspx) was equipped standardly in Visual Studio, because [it was equipped](http://www.ncover.com/forum/show_topic/1191) in the era of previous product [Moles](http://research.microsoft.com/en-us/projects/moles/). I can understand that Microsoft want to impound customers by own products, but... :[
