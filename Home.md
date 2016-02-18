Welcome to the Prig wiki!

# QUICK TOUR
Please see [README.md](https://github.com/urasandesu/Prig/blob/master/README.md)!

[[Source Code](https://github.com/urasandesu/Prig.Samples/tree/master/01.QuickTour)]
<br>
<br>




# FEATURES
## Calling Original Method
Depending on a test case, you may think that "I want to call original method, because I want to verify only the passed value." or "I want to just call indirectly at nth time". Prig provides the feature to call original method easily. For details, please see [this page](https://github.com/urasandesu/Prig/wiki/Calling-Original-Method)!

[[Source Code](https://github.com/urasandesu/Prig.Samples/tree/master/02.CallingOriginal)]



## Default Behavior
When you protect existing behavior via automated testing, tentatively, you may sometimes want to just check whether the method is called or not. For example, I guess there is the scene as follows: "I want to detect the invocation of any methods of the class `Environment`, because I want to know that whether the target method accesses the information of current environment, platform and so on." To achieve it, Prig supports the feature to modify the default behavior. For more details, please check [this page](https://github.com/urasandesu/Prig/wiki/Default-Behavior)!

[[Source Code](https://github.com/urasandesu/Prig.Samples/tree/master/03.DefaultBehavior)]



## Generics
"How do I hijack a generic type or a generic method?", you may have question like that at least once if you use Microsoft Fakes. Certainly, Fakes can also replace generics, but the API is inconsistent from others. Prig provides more easy and consistent way. For details, please see [this page](https://github.com/urasandesu/Prig/wiki/Generics)!

[[Source Code](https://github.com/urasandesu/Prig.Samples/tree/master/04.Generics)]



## Non-public Method Replacement
Do you like extension methods? It should not be abused, but sometimes it can achieve natural API on the design if it is the function that you want the library to support essentially as its layer. However, whether the library is opened against such extension depends on circumstances. Specifically, note the case that a method having internal class in its signature pertains. [This page](https://github.com/urasandesu/Prig/wiki/Non-Public-Method-Replacement) describes how solve it by Prig!

[[Source Code](https://github.com/urasandesu/Prig.Samples/tree/master/05.NonPublicReplacement)]




## Cooperation with Other Frameworks
Prig doesn't support the feature of traditional mocking frameworks, because I believe it can be done by just using them if they are OSS library :wink: [This page](https://github.com/urasandesu/Prig/wiki/Cooperation-with-Other-Frameworks) describes cooperation with [Moq](https://github.com/Moq/moq4), [NSubstitute](https://github.com/nsubstitute/NSubstitute), [Rhino Mocks](https://github.com/ayende/rhino-mocks) and [FakeItEasy](https://github.com/FakeItEasy/FakeItEasy).

[[Source Code](https://github.com/urasandesu/Prig.Samples/tree/master/06.CooperationWithOther)]




## Profilers Chain
The meaning of Profilers Chain is the feature that profilers are linked together and are run. You may think that "Are there any situation that links profilers together?". I believe it is yes. For details, please see [this page](https://github.com/urasandesu/Prig/wiki/Profilers-Chain)!

[[Source Code](https://github.com/urasandesu/Prig.Samples/tree/master/07.ProfilersChain)]




## Replace Three or More out/ref Parameter Method
As you know, out/ref parameters should avoid to use because there are some warnings to note as below: [CA1021: Avoid out parameters](https://msdn.microsoft.com/en-us/library/ms182131.aspx), [CA1045: Do not pass types by reference](https://msdn.microsoft.com/en-us/library/ms182146.aspx) and so on. Nevertheless, legacy code might not allow such rules. Prig supports [a certain amount of the signature pattern](https://github.com/urasandesu/Prig/wiki/Cheat-Sheet) same as Microsoft Fakes; otherwise you have to prepare it. We make up how to do that into [this page](https://github.com/urasandesu/Prig/wiki/Replace-Three-or-More-out-ref-Parameter-Method).

[[Source Code](https://github.com/urasandesu/Prig.Samples/tree/master/12.ThreeOrMoreOutRef)]
<br>
<br>




# CHEAT SHEET
In this [page](https://github.com/urasandesu/Prig/wiki/Cheat-Sheet), there are the method signatures that are supported by Prig and APIs that are explained in the above.
<br>
<br>




# PACKAGE MANAGER CONSOLE POWERSHELL REFERENCE
[This is the Package Manager Console Powershell reference](https://github.com/urasandesu/Prig/wiki/Package-Manager-Console-Powershell-Reference) to manage Prig. Please feel free to check them because they are no more than 5 commands :relaxed:
<br>
<br>




# COMMAND LINE REFERENCE
To execute administrative operation -- enhance/reduce the scope of application of Prig, execute an external process under the Prig, confirm assembly summary using in Prig and so on --, you can use `prig.exe`. [Its command line reference is here](https://github.com/urasandesu/Prig/wiki/Command-Line-Reference).
<br>
<br>




# APPVEYOR SUPPORT
[AppVeyor](https://www.appveyor.com/) is a CI service that you can use free for OSS. Now, you can also run the unit test with Prig there! The way to install and test is [here](https://github.com/urasandesu/Prig/wiki/AppVeyor-Support).
<br>
<br>




# MIGRATION
## From Microsoft Research Moles
Let's migrate [the sample that mocks with Moles against the class that embraces "Event-based Asynchronous Pattern"](http://neue.cc/2011/03/10_309.html) to Prig(with Moq). For more details, please check [this page](https://github.com/urasandesu/Prig/wiki/Mocking-Asynchronous-Pattern-by-Microsoft-Research-Moles)!

[[Source Code](https://github.com/urasandesu/Prig.Samples/tree/master/08.MolesMigration)]



## From Microsoft Fakes
[This page](https://github.com/urasandesu/Prig/wiki/Mocking-HttpWebRequest-by-Microsoft-Fakes) introduces Fakes -> Prig migration. I take the migration explanation that is listed in the section "Migrating from commercial and open source frameworks" of the article "[Better Unit Testing with Microsoft Fakes](http://vsartesttoolingguide.codeplex.com/releases)" for example. By the way, I believe that the way to leave Moq untouched is easier because Fakes has no features as a [Mock Object](http://xunitpatterns.com/Mock%20Object.html), Umm... :confused:

[[Source Code](https://github.com/urasandesu/Prig.Samples/tree/master/09.FakesMigration)]



## From Telerik JustMock

[[Source Code](https://github.com/urasandesu/Prig.Samples/tree/master/10.JustMockMigration)]


### Part 1
This is one of the series that implements the samples that are in the official documents of JustMock. In [this page](https://github.com/urasandesu/Prig/wiki/Final-Mocking-by-Telerik-JustMock), [Final Mocking samples](http://www.telerik.com/help/justmock/advanced-usage-final-mocking.html) are migrated to Prig.


### Part 2
This is one of the series that implements the samples that are in the official documents of JustMock, part 2. In [this page](https://github.com/urasandesu/Prig/wiki/Sealed-Mocking-by-Telerik-JustMock), [Sealed Mocking samples](http://www.telerik.com/help/justmock/advanced-usage-sealed-mocking.html) are migrated to Prig.


### Part 3
This is one of the series that implements the samples that are in the official documents of JustMock, part 3. In [this page](https://github.com/urasandesu/Prig/wiki/Static-Mocking-by-Telerik-JustMock), [Static Mocking samples](http://www.telerik.com/help/justmock/advanced-usage-static-mocking.html) are migrated to Prig.



## Test using MessageBox by Typemock Isolator
Typemock introduces [the sample that replaces MessageBox to a mock in Isolator's Quick Start](http://www.typemock.com/quick-start-page-core/). Also, you can migrate it to [Prig(with Moq)](https://github.com/urasandesu/Prig/wiki/Test-using-MessageBox-by-Typemock-Isolator).

[[Source Code](https://github.com/urasandesu/Prig.Samples/tree/master/11.IsolatorMigration)]




