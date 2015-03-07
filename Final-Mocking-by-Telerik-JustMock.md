_2015/03/07 unfinished_

This is one of the series that implements the samples that are in the official documents of JustMock. Let's migrate [Final Mocking samples](http://www.telerik.com/help/justmock/advanced-usage-final-mocking.html) to Prig.

In this sample, I employ the configuration that is added multiple projects to one solution because these are series(see also [Sealed Mocking](https://github.com/urasandesu/Prig.V2Docs/wiki/Sealed-Mocking-by-Telerik-JustMock), [Static Mocking](https://github.com/urasandesu/Prig.V2Docs/wiki/Static-Mocking-by-Telerik-JustMock)): 

[[Images/FINAL-_tilde_1/01.SolutionConfiguration.png]]

[[Images/FINAL-_tilde_1/02.DirectoryStructure.png]]

Now, I notice that this sample is different from previous samples([Moles](https://github.com/urasandesu/Prig.V2Docs/wiki/Mocking-Asynchronous-Pattern-by-Microsoft-Research-Moles), [Fakes](https://github.com/urasandesu/Prig.V2Docs/wiki/Mocking-HttpWebRequest-by-Microsoft-Fakes)), because the targets which are called indirectly are contained in the assembly which doesn't belong to GAC. 
Until now, it was no problem to perform the steps that make indirection stubs in the Package Manager Console. But now, I recommend that you also become to be able to use PowerShell. The Package Manager Console doesn't support nested prompt by its design. Therefore, there is the problem that it can never release the assemblies if it loaded the assemblies to analyze indirection targets once. In the first place, the features that are used mundanely - such as autocompletion, commands history and so on - are less functionality than PowerShell's. I think it is efficient that you will use the Package Manager Console when adding indirection stub settings or run tests and you will use PowerShell when analyzing a assembly.

**NOTE**: In the following explanation, note that the commands that start with `PM> ` are run in the Package Manager Console, but the commands that start with `PS> ` are run in the PowerShell.

After building `FinalMockingMigration`, open the Prig setup session in the PowerShell by the following command: 
```powershell
PM>  pstart

```

For your information, `pstart` is the alias of `Start-PrigSetup`. If the command is succeeded, the following window will be shown: 

[[Images/FINAL-_tilde_1/03.PrigSetupSession.png]]

```powershell
Welcome to Prig setup session!!


You can add the indirection settings from here. In this session, you can use `$ReferencedAssemblies` that contains all
referenced assemblies information of current project. For example, if you want to get the indirection settings for all
members of the type `Foo` that belongs to the referenced assembly `UntestableLibrary`, the following commands will achi
eve it:

PS> $ReferencedAssemblies

FullName
--------
mscorlib, Version=2.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089
System, Version=2.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089
MyLibrary, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null
UntestableLibrary, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null


PS> padd -ra $ReferencedAssemblies[-1]
PS> $ReferencedAssemblies[-1].GetTypes() | ? { $_.Name -eq 'Foo' } | pfind | pget | clip
PS> exit   # Then, paste the content on the clipboard to the stub setting file(e.g. `UntestableLibrary.v4.0.30319.v1.0.0.0.prig`).



See also the command's help `padd`, `pfind` and `pget`.



Current Project: FinalMockingMigrationTest
WARNING: Change the Current Project from `Default Project: ` on the Package Manager Console if it isn't what you want.


PS JustMockMigrationDemo>

```

As shown by the introduction on the prompt, you can get the indirection setting and analyze target assembly more easily than the Package Manager Console.

OK, at first, add the indirection setting for the assembly `FinalMockingMigration` by the following commands: 

```powershell
PS JustMockMigrationDemo> $ReferencedAssemblies

FullName
--------
mscorlib, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089
Moq, Version=4.2.1408.717, Culture=neutral, PublicKeyToken=69f491c39445e920
nunit.framework, Version=2.6.3.13283, Culture=neutral, PublicKeyToken=96d09a1eb7f44a77
System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089
System.Core, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089
System.Xml.Linq, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089
System.Data.DataSetExtensions, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089
Microsoft.CSharp, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a
System.Data, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089
System.Xml, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089
FinalMockingMigration, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null


PS JustMockMigrationDemo> padd -ra $ReferencedAssemblies[-1]
PS JustMockMigrationDemo>

```

`padd -ra` is the alias of `Add-PrigAssembly -ReferencedAssembly`. If `FinalMockingMigration.v4.0.30319.v1.0.0.0.prig` is added  to `FinalMockingMigrationTest`, it is success.

Let's go on to the next step. When confirming its types by `GetTypes`, you can see that the top 3 are targets. So, apply [the filter that is same as previous](https://github.com/urasandesu/Prig.V2Docs/wiki/Mocking-HttpWebRequest-by-Microsoft-Fakes) against them: 
```powershell
PS JustMockMigrationDemo> $ReferencedAssemblies[-1].GetTypes()

IsPublic IsSerial Name                                     BaseType
-------- -------- ----                                     --------
True     False    Foo                                      System.Object
False    True     EchoEventHandler                         System.MulticastDelegate
True     False    FooGeneric                               System.Object
False    False    Program                                  System.Object


PS JustMockMigrationDemo> $ReferencedAssemblies[-1].GetTypes()[0..2] | % { $_.GetMembers() } | ? { $_ -is [System.Reflec
tion.MethodBase] } | ? { !$_.IsAbstract } | ? { $_.DeclaringType -eq $_.ReflectedType }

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


PS JustMockMigrationDemo>

```

If the filtered results feel good, convert to the indirection stub settings, then copy to clipboard. Also, if you want to release the assembly that are finished analysis, you can do it by exiting the nested prompt: 
```powershell
PS JustMockMigrationDemo> $ReferencedAssemblies[-1].GetTypes()[0..2] | % { $_.GetMembers() } | ? { $_ -is [System.Reflec
tion.MethodBase] } | ? { !$_.IsAbstract } | ? { $_.DeclaringType -eq $_.ReflectedType } | pget | clip
PS JustMockMigrationDemo> exit

```

Go back to Visual Studio, and paste the indirection stub settings to `FinalMockingMigration.v4.0.30319.v1.0.0.0.prig`. Did it build successfully? OK, this introduction has become quite long, but let's migrate actually!


###Assert Final Method Setup
As described in [the sample for Fakes](https://github.com/urasandesu/Prig.V2Docs/wiki/Mocking-HttpWebRequest-by-Microsoft-Fakes), I recommend that you use Prig together with another mocking framework like [Moq](https://github.com/Moq/moq4), because Prig has no feature as [a Mock Object](http://xunitpatterns.com/Mock%20Object.html). However, most JustMock's samples are just introduced the behavior as [a Test Stub](http://xunitpatterns.com/Test%20Stub.html), so I also make Prig's samples consistent with it.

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

At the statement `fooProxy.EchoInt32().Body = (@this, arg1) => 10;`, Prig replaces the final method to the procedure that returns the constant value 10. I'm sure you are all right. Let's go next!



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

At the statement `fooProxy.FooPropGet().Body = @this => "bar";`, Prig replaces the final property to the procedure that returns the constant value "bar". Let's keep on going :D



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
This example explains replacing such callback as an event. Although I introduced in [the example for Moles](https://github.com/urasandesu/Prig.V2Docs/wiki/Mocking-Asynchronous-Pattern-by-Microsoft-Research-Moles), it requests a little technique to implement.
```cs
[Test]
public void Prig_should_assert_on_method_callbacks()
{
    using (new IndirectionsContext())
    {
        // Arrange
        var handler = default(Foo.EchoEventHandler);

        var fooProxy = new PProxyFoo();
        fooProxy.AddOnEchoCallbackFooEchoEventHandler().Body = (@this, value) => handler += value;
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

1. Like the statement `fooProxy.AddOnEchoCallbackFooEchoEventHandler().Body = (@this, value) => handler += value;`, hijack the subscript operator(`+=`) of the event you want to replace, and bind the passed handler(`value`) to the delegate for testing(`handler`).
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

You know, very easy! See also [the main feature's explanation](https://github.com/urasandesu/Prig.V2Docs/wiki/Generics).
