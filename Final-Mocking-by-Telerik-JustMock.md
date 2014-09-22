This is one of the series that implements the samples that are in the official documents of JustMock. Let's migrate [Final Mocking samples](http://www.telerik.com/help/justmock/advanced-usage-final-mocking.html) to Prig.

In this sample, I employ the configuration that is added multiple projects to one solution because these are series(see also [Sealed Mocking](https://github.com/urasandesu/Prig/wiki/Sealed-Mocking-by-Telerik-JustMock), [Static Mocking](https://github.com/urasandesu/Prig/wiki/Static-Mocking-by-Telerik-JustMock)): 

[[Images/FINAL-~1/01.SolutionConfiguration.png]]

[[Images/FINAL-~1/02.DirectoryStructure.png]]

Now, I notice that this sample is different from previous samples([Moles](https://github.com/urasandesu/Prig/wiki/Mocking-Asynchronous-Pattern-by-Microsoft-Research-Moles), [Fakes](https://github.com/urasandesu/Prig/wiki/Mocking-HttpWebRequest-by-Microsoft-Fakes)), because the targets which are called indirectly are contained in the assembly which doesn't belong to GAC. 
Until now, it was no problem to perform the steps that make indirection stubs in the Package Manager Console. But now, I recommend that you also become to be able to use PowerShell. The Package Manager Console doesn't support nested prompt by its design. Therefore, there is the problem that it can never release the assemblies if it loaded the assemblies to analyze indirection targets once. In the first place, the features that are used mundanely - such as autocompletion, commands history and so on - are less functionality than PowerShell's. I think it is efficient that you will use the Package Manager Console when adding indirection stub settings or run tests and you will use PowerShell when analyzing a assembly.

**NOTE**: In the following explanation, note that the commands that start with `PM> ` are run in the Package Manager Console, but the commands that start with `PS> ` are run in the PowerShell.

After building `FinalMockingMigration`, open the output directory and run the following commands. Don't forget to select the target test project as `Default project:` because there are a lot of the projects: 
```powershell
PM>  dir


    Directory: C:\Users\Akira\Documents\Visual Studio 2013\Projects\JustMockMigrationDemo


Mode                LastWriteTime     Length Name
----                -------------     ------ ----
d----        2014/09/16      6:37            FinalMockingMigration
d----        2014/09/16     20:30            FinalMockingMigrationTest
d----        2014/09/16      6:35            packages
d----        2014/09/16     20:32            SealedMockingMigration
d----        2014/09/16     20:34            SealedMockingMigrationTest
d----        2014/09/16     20:37            StaticMockingMigration
d----        2014/09/16     20:40            StaticMockingMigrationTest
-a---        2014/09/16      6:31       3665 JustMockMigrationDemo.sln


PM>  cd .\FinalMockingMigration\bin\Debug
PM>  dir


    Directory: C:\Users\Akira\Documents\Visual Studio 2013\Projects\JustMockMigrationDemo\FinalMockingMigration\bin\Debug


Mode                LastWriteTime     Length Name
----                -------------     ------ ----
-a---        2014/09/16      6:38       6144 FinalMockingMigration.exe
-a---        2014/09/16      6:30        189 FinalMockingMigration.exe.config
-a---        2014/09/16      6:38      13824 FinalMockingMigration.pdb
-a---        2014/09/17      6:31      23168 FinalMockingMigration.vshost.exe
-a---        2014/09/16      6:30        189 FinalMockingMigration.vshost.exe.config
-a---        2013/06/18     21:28        490 FinalMockingMigration.vshost.exe.manifest


PM>  padd -af (dir .\FinalMockingMigration.exe).FullName
PM>

```

For your information, `padd -af` is the alias of `Add-PrigAssembly -AssemblyFrom`. Note that you have to pass the full path to the argument of the command if adding the indirection stub settings of the assembly that doesn't belong to GAC. In the PowerShell, you can get the full file path by the command `(dir <target file>).FullName`. If `FinalMockingMigration.v4.0.30319.v1.0.0.0.prig` is added  to `FinalMockingMigrationTest`, it is success.

OK, next, let's run PowerShell on the output directory of `FinalMockingMigration` and analyze an assembly. If you are using Windows 8, I think the keyboard combination `Alt, F, R` under showing the target directory in the explorer is very useful. Confirm the current location, then start nested prompt: 
```powershell
PS> $pwd

Path
----
C:\Users\Akira\Documents\Visual Studio 2013\Projects\JustMockMigrationDemo\FinalMockingMigration\bin\Debug


PS> powershell
Windows PowerShell
Copyright (C) 2013 Microsoft Corporation. All rights reserved.

PS>

```

The various commands - `Find-IndirectionTarget`, `Get-IndirectionStubSetting` and so on - that are become to enable using in the Package Manager Console after installing Prig are located in the module `$(SolutionDir)\packages\Prig.<version>\tools\Urasandesu.Prig`. So, import it to PowerShell: 
```powershell
PS> ipmo "C:\Users\Akira\Documents\Visual Studio 2013\Projects\JustMockMigrationDemo\packages\Prig.0.0.0-alpha8\tools\Urasandesu.Prig"
PS> gmo

ModuleType Version    Name                                ExportedCommands
---------- -------    ----                                ----------------
Manifest   3.1.0.0    Microsoft.PowerShell.Management     {Add-Computer, Add-Content, Checkpoint-Computer, Clear-Con...
Manifest   3.1.0.0    Microsoft.PowerShell.Utility        {Add-Member, Add-Type, Clear-Variable, Compare-Object...}
Script     0.0.0.0    Urasandesu.Prig                     {Add-PrigAssembly, ConvertTo-PrigAssemblyName, Find-Indire...


PS>

```

You have to pass the full path to `System.Reflection.Assembly.LoadFrom(string)` if you want to load the assembly that doesn't belong to GAC. In the PowerShell, you can get... we have already done it a little while ago ;)
```powershell
PS> dir


    Directory: C:\Users\Akira\Documents\Visual Studio 2013\Projects\JustMockMigrationDemo\FinalMockingMigration\bin\Debug


Mode                LastWriteTime     Length Name
----                -------------     ------ ----
-a---        2014/09/16      6:38       6144 FinalMockingMigration.exe
-a---        2014/09/16      6:30        189 FinalMockingMigration.exe.config
-a---        2014/09/16      6:38      13824 FinalMockingMigration.pdb
-a---        2014/09/17      6:31      23168 FinalMockingMigration.vshost.exe
-a---        2014/09/16      6:30        189 FinalMockingMigration.vshost.exe.config
-a---        2013/06/18     21:28        490 FinalMockingMigration.vshost.exe.manifest


PS> (dir .\FinalMockingMigration.exe).FullName
C:\Users\Akira\Documents\Visual Studio 2013\Projects\JustMockMigrationDemo\FinalMockingMigration\bin\Debug\FinalMockingMigration.exe

```

After loading the assembly, assign it to a variable. By the way, the best part of PowerShell is such flow that calling the executed command from history and running again with little editing, I think. If you try to do same thing in the Package Manager Console, you have to go way back the duplicative history interminably, you will encounter unintended erasure by autocomplete and so on. I'm sure that you will feel a lot of frustration :(
```powershell
PS> [System.Reflection.Assembly]::LoadFrom((dir .\FinalMockingMigration.exe).FullName)

GAC    Version        Location
---    -------        --------
False  v4.0.30319     C:\Users\Akira\Documents\Visual Studio 2013\Projects\JustMockMigrationDemo\FinalMockingMigrati...


PS> $asmInfo = [System.Reflection.Assembly]::LoadFrom((dir .\FinalMockingMigration.exe).FullName)
PS>

```

When confirming its types by `GetTypes`, you can see that the top 3 are targets. Let's apply [the filter that is same as previous](https://github.com/urasandesu/Prig/wiki/Mocking-HttpWebRequest-by-Microsoft-Fakes) against them: 
```powershell
PS> $asmInfo.GetTypes()

IsPublic IsSerial Name                                     BaseType
-------- -------- ----                                     --------
True     False    Foo                                      System.Object
False    True     EchoEventHandler                         System.MulticastDelegate
True     False    FooGeneric                               System.Object
False    False    Program                                  System.Object


PS> ($asmInfo.GetTypes())[0..2] | % { $_.GetMembers() } | ? { $_ -is [System.Reflection.MethodBase] } | ? { !$_.IsAbstract } | ? { $_.DeclaringType -eq $_.ReflectedType }

Method
------
Int32 Execute(Int32, Int32)
Int32 Execute(Int32)
Int32 Echo(Int32)
System.String get_FooProp()
Void set_FooProp(System.String)
Void add_OnEchoCallback(EchoEventHandler)
Void remove_OnEchoCallback(EchoEventHandler)
Void .ctor()
Void Invoke(Boolean)
System.IAsyncResult BeginInvoke(Boolean, System.AsyncCallback, System.Object)
Void EndInvoke(System.IAsyncResult)
Void .ctor(System.Object, IntPtr)
TRet Echo[T,TRet](T)
Void .ctor()


PS>

```

If the filtered results feel good, convert to the indirection stub settings, then copy to clipboard. In addition, if you want to release the assembly that are finished analysis, you can do it by exiting the nested prompt: 
```powershell
PS> ($asmInfo.GetTypes())[0..2] | % { $_.GetMembers() } | ? { $_ -is [System.Reflection.MethodBase] } | ? { !$_.IsAbstract } | ? { $_.DeclaringType -eq $_.ReflectedType } | pget | clip
PS> exit
PS>

```

Go back to Visual Studio, and paste the indirection stub settings to `FinalMockingMigration.v4.0.30319.v1.0.0.0.prig`. Did it build successfully? OK, this introduction has become quite long, but let's migrate actually!


###Assert Final Method Setup
As described in [the sample for Fakes](https://github.com/urasandesu/Prig/wiki/Mocking-HttpWebRequest-by-Microsoft-Fakes), I recommend that you use Prig together with another mocking framework like [Moq](https://github.com/Moq/moq4), because Prig has no feature as [a Mock Object](http://xunitpatterns.com/Mock%20Object.html). However, most JustMock's samples are just introduced the behavior as [a Test Stub](http://xunitpatterns.com/Test%20Stub.html), so I also make Prig's samples consistent with it.

At first, let's replace the return value of a final method: 
```cs
[Test]
public void Prig_should_setup_a_call_to_a_final_method()
{
    using (new IndirectionsContext())
    {
        // Arrange
        var fooProxy = new PProxyFoo();
        fooProxy.EchoInt32().Body = (@this, arg1) => 10;
        var foo = (Foo)fooProxy;


        // Act
        var actual = foo.Echo(1);


        // Assert
        Assert.AreEqual(10, actual);
    }
}
```

At the statement `fooProxy.EchoInt32().Body = (@this, arg1) => 10;`, Prig replaces a final method to the procedure that returns the constant value 10. I'm sure you are all right. Let's go next!



###Assert Property Get
This is the example that replaces a final property: 
```cs
[Test]
public void Prig_should_setup_a_call_to_a_final_property()
{
    using (new IndirectionsContext())
    {
        // Arrange
        var fooProxy = new PProxyFoo();
        fooProxy.FooPropGet().Body = @this => "bar";
        var foo = (Foo)fooProxy;


        // Act
        var actual = foo.FooProp;


        // Assert
        Assert.AreEqual("bar", actual);
    }
}
```

At the statement `fooProxy.FooPropGet().Body = @this => "bar";`, Prig replaces a final property to the procedure that returns the constant value "bar". Let's keep on going :D



###Assert Property Set
This example is verifying the setter of a final property. In this example, I think that it is easier to use [Moq](https://github.com/Moq/moq4): 
```cs
[Test]
[ExpectedException(typeof(MockException))]
public void Prig_should_assert_property_set()
{
    using (new IndirectionsContext())
    {
        // Arrange
        var fooProxy = new PProxyFoo();
        var fooPropSetMock = new Mock<IndirectionAction<Foo, string>>(MockBehavior.Strict);
        fooPropSetMock.Setup(_ => _(fooProxy, "ping"));
        fooProxy.FooPropSetString().Body = fooPropSetMock.Object;
        var foo = (Foo)fooProxy;


        // Act, Assert
        foo.FooProp = "foo";
    }
}
```

`Telerik.JustMock.Behavior.Strict` falls into `Moq.MockBehavior.Strict`. Therefore, if you call the target member with any arguments that aren't satisfied the specified condition at `Setup`, it will become to throw `MockException`.



###Assert Method Overloads
Let's replace each final method overloads. I believe that you will not hesitate at all if you added the indirection stub settings correctly.
```cs
[Test]
public void Prig_should_assert_on_method_overload()
{
    using (new IndirectionsContext())
    {
        // Arrange
        var fooProxy = new PProxyFoo();
        fooProxy.ExecuteInt32().Body = (@this, arg1) => arg1;
        fooProxy.ExecuteInt32Int32().Body = (@this, arg1, arg2) => arg1 + arg2;
        var foo = (Foo)fooProxy;


        // Act, Assert
        Assert.AreEqual(1, foo.Execute(1));
        Assert.AreEqual(2, foo.Execute(1, 1));
    }
}
```

There is no significant problem? Let's go next.



###Assert Method Callbacks
This example explains replacing such callback as an event. Although I introduced in [the example for Moles](https://github.com/urasandesu/Prig/wiki/Mocking-Asynchronous-Pattern-by-Microsoft-Research-Moles), it requests a little technique to implement.
```cs
[Test]
public void Prig_should_assert_on_method_callbacks()
{
    using (new IndirectionsContext())
    {
        // Arrange
        var handler = default(Foo.EchoEventHandler);

        var fooProxy = new PProxyFoo();
        fooProxy.AddOnEchoCallbackEchoEventHandler().Body = (@this, value) => handler += value;
        fooProxy.EchoInt32().Body = (@this, arg1) => { handler(true); return arg1; };

        var foo = (Foo)fooProxy;

        var called = false;
        foo.OnEchoCallback += echoed => called = echoed;


        // Act
        foo.Echo(10);


        // Assert
        Assert.IsTrue(called);
    }
}
```

The implementation flow is as the followings: 

1. Like the statement `fooProxy.AddOnEchoCallbackEchoEventHandler().Body = (@this, value) => handler += value;`, hijack the subscript operator(`+=`) of the event you want to replace, and bind the passed handler(`value`) to the delegate for testing(`handler`).
2. At the timing that you want to raise the original event, invoke the delegate that is bound at step 1(`handler`) instead of it.

This will enable that you get the effect that is same as to fire the original event.



###Assert Generic Types and Methods
This is the example that replaces generic types and methods: 
```cs
[Test]
public void Prig_should_assert_on_generic_types_and_method()
{
    using (new IndirectionsContext())
    {
        // Arrange
        var expected = "ping";

        var fooGenericProxy = new PProxyFooGeneric();
        fooGenericProxy.EchoOfTOfTRetT<string, string>().Body = (@this, s) => s;

        var fooGeneric = (FooGeneric)fooGenericProxy;


        // Act
        var actual = fooGeneric.Echo<string, string>(expected);


        // Assert
        Assert.AreEqual(expected, actual);
    }
}
```

You know, very easy! See also [the main feature's explanation](https://github.com/urasandesu/Prig/wiki/Generics).
