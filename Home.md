Welcome to the Prig wiki!

# QUICK TOUR
Please see [README.md](https://github.com/urasandesu/Prig/blob/master/README.md)!
<br>
<br>
<br>
<br>




# FEATURES
## Calling Original Method
Depending on a test case, you may think that "I want to call original method, and verify only the passed value", or "I want to just call indirectly at nth time". Prig provides the feature to call original method easily. For details, [please see this page!](https://github.com/urasandesu/Prig/wiki/Calling-Original-Method)



## Default Behavior
When you protect existing behavior via automated testing, tentatively you sometimes want to just check whether the method is called or not. For example, I think there is the scene as follows: "I want to detect the invocation of any methods of the class `Environment`, because I want to know that whether the target method accesses the information of current environment or platform." To achieve it, Prig supports the feature to modify the default behavior of their indirections. For more details, [please check this page!](https://github.com/urasandesu/Prig/wiki/Default-Behavior)



## Generics
How do I hijack a generic type or a generic method? For details, [please see this page!](https://github.com/urasandesu/Prig/wiki/Generics)



## Non-public Method Replacement
Do you like extension methods? It should not be abused, but sometimes it can achieve natural API on the design if it is the function that you want the library to support essentially as its layer. However, whether the library is opened against such extension depends on circumstances. Specifically, note the case that a method having internal class in its signature pertains. [This page describes how solve it by Prig](https://github.com/urasandesu/Prig/wiki/Non-Public-Method-Replacement)!




## Profilers Chain
The meaning of Profilers Chain is the feature that profilers are linked together and are run. You may think that "Are there any situation that links profilers together?". I believe it is yes. For details, [please see this page!](https://github.com/urasandesu/Prig/wiki/Profilers-Chain)
<br>
<br>
<br>
<br>




# COMBINATION OF OTHER FRAMEWORKS
Prig doesn't support the feature of traditional mocking frameworks, because I believe it can be done by just using them :) 

Let me say the test for the following class: 
```cs
using System;
using System.ComponentModel;
using System.Runtime.CompilerServices;

namespace TraditionalMockingFrameworkSample
{
    public class NotifyingObject : INotifyPropertyChanged
    {
        public event PropertyChangedEventHandler PropertyChanged;

        int m_valueWithRandomAdded;
        public int ValueWithRandomAdded
        {
            get { return m_valueWithRandomAdded; }
            set
            {
                m_valueWithRandomAdded = value;
                m_valueWithRandomAdded += new Random((int)DateTime.Now.Ticks).Next();
                OnPropertyChanged();
            }
        }

        protected virtual void OnPropertyChanged([CallerMemberName] string propertyName = "")
        {
            var handler = PropertyChanged;
            if (handler == null)
                return;

            handler(this, new PropertyChangedEventArgs(propertyName));
        }
    }
}
```

I think you probably want to test that "`ValueWithRandomAdded` should raise `PropertyChanged` event with its name." or "`ValueWithRandomAdded` should hold passed value + `Random.Next()`.". So, I will introduce combination examples to test with using [Moq](https://github.com/Moq/moq4), [NSubstitute](https://github.com/nsubstitute/NSubstitute), [Rhino Mocks](https://github.com/ayende/rhino-mocks) and [FakeItEasy](https://github.com/FakeItEasy/FakeItEasy).


## Using Moq
About combination examples of Moq. For details, [please see this page!](https://github.com/urasandesu/Prig/wiki/Using-Moq)


## Using NSubstitute
About combination examples of NSubstitute. For details, [please see this page!](https://github.com/urasandesu/Prig/wiki/Using-NSubstitute)


## Using Rhino Mocks
About combination examples of Rhino Mocks. For details, [please see this page!](https://github.com/urasandesu/Prig/wiki/Using-Rhino-Mocks)


## Using FakeItEasy
About combination examples of FakeItEasy. For details, [please see this page!](https://github.com/urasandesu/Prig/wiki/Using-FakeItEasy)
<br>
<br>
<br>
<br>




# MIGRATION
## Mocking Asynchronous Pattern by Microsoft Research Moles
Let's migrate [the sample that mocks with Moles against the class that embraces "Event-based Asynchronous Pattern"](http://neue.cc/2011/03/10_309.html) to Prig(with Moq). For more information, [please check this page!](https://github.com/urasandesu/Prig/wiki/Mocking-Asynchronous-Pattern-by-Microsoft-Research-Moles)


## Mocking HttpWebRequest by Microsoft Fakes
[This page](https://github.com/urasandesu/Prig/wiki/Mocking-HttpWebRequest-by-Microsoft-Fakes) introduces Fakes -> Prig migration, also I take the migration explanation that is listed in the section "Migrating from commercial and open source frameworks" of the article "[Better Unit Testing with Microsoft Fakes](http://vsartesttoolingguide.codeplex.com/releases)" for example. By the way, I believe that the way to leave Moq untouched is easier because Fakes has no features as a [Mock Object](http://xunitpatterns.com/Mock%20Object.html), Umm... :{


## Final Mocking by Telerik JustMock
This is one of the series that implements the samples that are in the official documents of JustMock. [In this page](https://github.com/urasandesu/Prig/wiki/Final-Mocking-by-Telerik-JustMock), [Final Mocking samples](http://www.telerik.com/help/justmock/advanced-usage-final-mocking.html) are migrated to Prig.


## Sealed Mocking by Telerik JustMock
This is one of the series that implements the samples that are in the official documents of JustMock, part 2. [In this page](https://github.com/urasandesu/Prig/wiki/Sealed-Mocking-by-Telerik-JustMock), [Sealed Mocking samples](http://www.telerik.com/help/justmock/advanced-usage-sealed-mocking.html) are migrated to Prig.


## Static Mocking by Telerik JustMock
This is one of the series that implements the samples that are in the official documents of JustMock, part 3. [In this page](https://github.com/urasandesu/Prig/wiki/Static-Mocking-by-Telerik-JustMock), [Static Mocking samples](http://www.telerik.com/help/justmock/advanced-usage-static-mocking.html) are migrated to Prig.


## Test using MessageBox by Typemock Isolator
Typemock introduces [the sample that replaces MessageBox to a mock in Isolator's Quick Start](http://www.typemock.com/quick-start-page-core/). Also, [you can migrate it to Prig(with Moq)](https://github.com/urasandesu/Prig/wiki/Test-using-MessageBox-by-Typemock-Isolator).




