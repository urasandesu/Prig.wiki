Let's migrate [the sample that mocks with Moles against the class that embraces "Event-based Asynchronous Pattern"](http://neue.cc/2011/03/10_309.html) to Prig(with Moq). Search the keyword "ShowGoogle" on the page, and you will find the example.

Let's create a class `ULWebClient` which have the method `ShowGoogle` in the project `MolesMigrationDemo`, and create its test project `MolesMigrationDemoTest`: 

[[Images/MOCKIN~1/01.MolesMigrationDemo.png]]

```cs
using System;
using System.Net;

namespace MolesMigrationDemo
{
    public class ULWebClient
    {
        public static void ShowGoogle()
        {
            var client = new WebClient();
            client.DownloadStringCompleted += (sender, e) =>
            {
                Console.WriteLine(e.Result);
            };
            client.DownloadStringAsync(new Uri("http://google.co.jp/"));
        }
    }
}
```

Add the assembly reference NUnit to `MolesMigrationDemoTest`, then install Prig in accordance with [README.md](https://github.com/urasandesu/Prig/blob/master/README.md). Oh, don't forget adding [Moq](https://www.nuget.org/packages/moq/): 

[[Images/MOCKIN~1/02.InstalledPrig.png]]

Run the following commands and create indirection stub settings, because we have to enable mocking `Console` which belongs in the `mscorlib` and `WebClient`, `DownloadStringCompletedEventArgs` which belong in the `System`: 
```powershell
PM> padd -as "mscorlib, Version=4.0.0.0"
PM> padd -as "System, Version=4.0.0.0"
```

`padd -as` is the alias for `Add-PrigAssembly -Assembly`. By running this commands, `mscorlib.v4.0.30319.v4.0.0.0.prig` and `System.v4.0.30319.v4.0.0.0.prig` are added to the test project: 

[[Images/MOCKIN~1/03.Add-PrigAssembly.png]]

Next, run the following commands. It means that copying the indirection setting for `Console` to the clipboard. So, paste it to `mscorlib.v4.0.30319.v4.0.0.0.prig`: 
```powershell
PM> pfind ([System.Console]) 'WriteLine\(System.String\)' | pget | clip
```

For your information, let me explain each alias, `pfind` is `Find-IndirectionTarget` and `pget` is `Get-IndirectionStubSetting`. It goes like this: 

<a href="https://github.com/urasandesu/Prig/wiki/Images/MOCKIN~1/04.IndirectionSettingForConsole.png"><img src="https://github.com/urasandesu/Prig/wiki/Images/MOCKIN~1/04.IndirectionSettingForConsole.png" height="70%" width="70%" /></a>

Similarly, create the settings for `WebClient` and `DownloadStringCompletedEventArgs`. `Get-IndirectionStubSetting` can make stub settings it think the best if you just pass an array of `MethodBase`, so it is no problem using the results that are taken from standard Reflection API and are filtered by PowerShell: 
```powershell
PM> $targets = [System.Net.WebClient].GetMembers([System.Reflection.BindingFlags]'Public, Instance') | ? { $_ -is [System.Reflection.MethodBase] } | ? { $_.ToString() -match 'DownloadString' }
PM> $targets += [System.Net.DownloadStringCompletedEventArgs].GetMembers([System.Reflection.BindingFlags]'Public, Instance') | ? { $_ -is [System.Reflection.MethodBase] } | ? { $_.ToString() -match 'Result' }
PM> $targets | pget | clip
```

Then, paste the results to `System.v4.0.30319.v4.0.0.0.prig` as follows: 

<a href="https://github.com/urasandesu/Prig/wiki/Images/MOCKIN~1/05.IndirectionSettingForWebClientAndMisc.png"><img src="https://github.com/urasandesu/Prig/wiki/Images/MOCKIN~1/05.IndirectionSettingForWebClientAndMisc.png" height="70%" width="70%" /></a>


NOTE: if you want to add the indirection stub against the class which the stub has been already created, you have to delete the result directory, because the stub rebuilds only a small part. The directories `mscorlib.v4.0.30319.v4.0.0.0.AMD64.Prig` and `System.v4.0.30319.v4.0.0.0.MSIL.Prig` which are located just below `MolesMigrationDemoTest` are that.

[[Images/MOCKIN~1/06.IndirectionSettingAutoGen.png]]

Now, the build succeeded? If it is true, you can use the indirection stubs. You can migrate from the original example to the followings: 
```cs
using MolesMigrationDemo;
using Moq;
using NUnit.Framework;
using System.Net;
using System.Net.Prig;
using System.Prig;
using Urasandesu.Prig.Framework;

namespace MolesMigrationDemoTest
{
    [TestFixture]
    public class ULWebClientTest
    {
        [Test]
        public void ShowGoogle_should_write_response_from_google_to_standard_output()
        {
            // Prig has no attributes like HostType("Moles"). Use using (new IndirectionsContext()) instead of that.
            using (new IndirectionsContext())
            {
                // Arrange 
                var handler = default(DownloadStringCompletedEventHandler);
                handler = (sender, e) => { };

                // AllInstances that is the feature of Moles to mock all instance members doesn't exist, because it is default feature.
                PWebClient.AddDownloadStringCompletedDownloadStringCompletedEventHandler().Body = (@this, value) => handler += value;
                PWebClient.RemoveDownloadStringCompletedDownloadStringCompletedEventHandler().Body = (@this, value) => handler -= value;
                PWebClient.DownloadStringAsyncUri().Body = (@this, address) =>
                {
                    // Use the stub that starts with PProxy if you want to mock against one instance.
                    var e = new PProxyDownloadStringCompletedEventArgs();
                    e.ResultGet().Body = @this_ => "google!modoki";
                    handler(@this, e);
                };
                var mockWriteLine = new Mock<IndirectionAction<string>>();
                mockWriteLine.Setup(_ => _(It.IsAny<string>()));
                PConsole.WriteLineString().Body = mockWriteLine.Object;


                // Act 
                ULWebClient.ShowGoogle();


                // Assert 
                mockWriteLine.Verify(_ => _("google!modoki"), Times.Once());
            }
        }
    }
}
```



Welcome to the Prig wiki!

_unfinished ... 2014/09/07_
