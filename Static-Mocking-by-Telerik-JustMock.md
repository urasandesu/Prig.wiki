This is one of the series that implements the samples that are in the official documents of JustMock, part 3. Let's migrate [Static Mocking samples](http://www.telerik.com/help/justmock/advanced-usage-static-mocking.html) to Prig.

In this sample, as same as the previous, I employ the configuration that is added multiple projects to one solution because these are series(see also [Final Mocking](https://github.com/urasandesu/Prig/wiki/Final-Mocking-by-Telerik-JustMock), [Sealed Mocking](https://github.com/urasandesu/Prig/wiki/Sealed-Mocking-by-Telerik-JustMock)). Let me continue explanation with Package Manager Console and PowerShell in the same way as the previous example [Sealed Mocking](https://github.com/urasandesu/Prig/wiki/Sealed-Mocking-by-Telerik-JustMock). Each used command was explained in the previous example, so for more details, please see also it. 

OK, let's make indirection stub settings. Open the Package Manager Console and **CHANGE `Default project: ` TO YOUR TEST PROJECT**: 
```powershell
PM>  dir


    Directory: C:\Users\Akira\Documents\Visual Studio 2013\Projects\JustMockMigrationDemo


Mode                LastWriteTime     Length Name
----                -------------     ------ ----
d----        2014/09/17     19:34            FinalMockingMigration
d----        2014/09/23     16:55            FinalMockingMigrationTest
d----        2014/09/28      8:46            packages
d----        2014/09/27      6:45            SealedMockingMigration
d----        2014/09/27      7:06            SealedMockingMigrationTest
d----        2014/09/16     20:37            StaticMockingMigration
d----        2014/09/21     11:35            StaticMockingMigrationTest
-a---        2014/09/16      6:31       3665 JustMockMigrationDemo.sln


PM>  cd .\StaticMockingMigration\bin\Debug
PM>  dir


    Directory: C:\Users\Akira\Documents\Visual Studio 2013\Projects\JustMockMigrationDemo\StaticMockingMigration\bin\Debug


Mode                LastWriteTime     Length Name
----                -------------     ------ ----
-a---        2014/09/25      6:18       5120 StaticMockingMigration.exe
-a---        2014/09/16      6:31        189 StaticMockingMigration.exe.config
-a---        2014/09/25      6:18      15872 StaticMockingMigration.pdb


PM>  padd -af (dir .\StaticMockingMigration.exe).FullName
PM>  padd -as "System.Web, Version=4.0.0.0"
PM>  

```

Next, analyze your assembly. Open the PowerShell, and get the information by the following commands: 
```powershell
PS> $pwd

Path
----
C:\Users\Akira\Documents\Visual Studio 2013\Projects\JustMockMigrationDemo\StaticMockingMigration\bin\Debug


PS> powershell
Windows PowerShell
Copyright (C) 2013 Microsoft Corporation. All rights reserved.

PS> ipmo "C:\Users\Akira\Documents\Visual Studio 2013\Projects\JustMockMigrationDemo\packages\Prig.0.0.0-alpha9\tools\Urasandesu.Prig"
PS> dir


    Directory: C:\Users\Akira\Documents\Visual Studio 2013\Projects\JustMockMigrationDemo\StaticMockingMigration\bin\Debug


Mode                LastWriteTime     Length Name
----                -------------     ------ ----
-a---        2014/09/28     11:51       5632 StaticMockingMigration.exe
-a---        2014/09/16      6:31        189 StaticMockingMigration.exe.config
-a---        2014/09/28     11:51      17920 StaticMockingMigration.pdb


PS> $asmInfo = [System.Reflection.Assembly]::LoadFrom((dir .\StaticMockingMigration.exe).FullName)
PS> $asmInfo.GetTypes()

IsPublic IsSerial Name                                     BaseType
-------- -------- ----                                     --------
True     False    Foo                                      System.Object
False    False    FooInternal                              System.Object
True     False    FooStatic                                System.Object
True     False    Bar                                      System.Object
True     False    BarExtensions                            System.Object
False    False    Program                                  System.Object


PS> $asmInfo.GetTypes() | pfind

Method
------
Void Submit()
Int32 Execute(Int32)
Int32 get_FooProp()
Void set_FooProp(Int32)
Void .cctor()
Void .ctor()
Void DoIt()
Void .ctor()
Void Do()
Void Execute()
Void .ctor()
Int32 Echo(StaticMockingMigration.Bar, Int32)
Void Main(System.String[])
Void .ctor()


PS> $asmInfo.GetTypes() | pfind | pget | clip    # About this results, paste to StaticMockingMigration.v4.0.30319.v1.0.0.0.prig
PS> $asmInfo = [System.Reflection.Assembly]::LoadWithPartialName("System.Web")
PS> $asmInfo.GetTypes() | ? { $_.Name -eq 'httpcontext' }

IsPublic IsSerial Name                                     BaseType
-------- -------- ----                                     --------
True     False    HttpContext                              System.Object


PS> $asmInfo.GetTypes() | ? { $_.Name -eq 'httpcontext' } | pfind -m 'get_current\b'

Method
------
System.Web.HttpContext get_Current()


PS> $asmInfo.GetTypes() | ? { $_.Name -eq 'httpcontext' } | pfind -m 'get_current\b' | pget | clip    # About this results, paste to System.Web.v4.0.30319.v4.0.0.0.prig
PS> exit
PS>

```

Go back Visual Studio, paste to each indirection setting `StaticMockingMigration.v4.0.30319.v1.0.0.0.prig`, `System.Web.v4.0.30319.v4.0.0.0.prig`. Is the build successful? OK. Let's migrate actually!



###Static Constructor Mocking
The indirection stub for a static constructor is named `StaticConstructor` literally: 
```cs
[Test]
public void Prig_should_arrange_static_function()
{
    using (new IndirectionsContext())
    {
        // Arrange
        PFoo.StaticConstructor().Body = () => { };
        PFoo.FooPropGet().Body = () => 0;

        
        // Act
        var actual = Foo.FooProp;

        
        // Assert
        Assert.AreEqual(0, actual);
    }
}
```



###General Static Method Mocking
This is general static method mocking. Well, it seems that collaborating with Moq is more easily understandable: 
```cs
[Test]
public void Prig_should_throw_when_not_arranged()
{
    using (new IndirectionsContext())
    {
        // Arrange
        PFoo.StaticConstructor().Body = () => { };

        var executeMock = new Mock<IndirectionFunc<int, int>>(MockBehavior.Strict);
        executeMock.Setup(_ => _(10)).Returns(10);
        PFoo.ExecuteInt32().Body = executeMock.Object;

        var submitMock = new Mock<IndirectionAction>(MockBehavior.Strict);
        PFoo.Submit().Body = submitMock.Object;


        // Act, Assert
        Assert.AreEqual(10, Foo.Execute(10));
        Assert.Throws<MockException>(() => Foo.Submit());
    }
}
```

By the way, I like `Assert.Throws` than `ExpectedException` personally. Because in the case of using `ExpectedException`, even if the exception is occurred at unintended place(e.g. in the above example, when `Foo.Execute(10)` throws the exception), the test will be performed successfully.



###Mocking Static Property Get
Replace the getter of an static property. I think I have explained several times, but... I introduce just in case :)
```cs
[Test]
public void Prig_should_fake_static_property_get()
{
    using (new IndirectionsContext())
    {
        // Arrange
        PFoo.StaticConstructor().Body = () => { };

        var called = false;
        PFoo.FooPropGet().Body = () => { called = true; return 1; };

        
        // Act
        var actual = Foo.FooProp;

        
        // Assert
        Assert.AreEqual(1, actual);
        Assert.IsTrue(called);
    }
}
```



###Mocking Static Property Set
Replace the setter of an static property: 
```cs
[Test]
public void Prig_should_fake_static_property_set()
{
    using (new IndirectionsContext())
    {
        // Arrange
        PFoo.StaticConstructor().Body = () => { };

        var fooPropSetMock = new Mock<IndirectionAction<int>>(MockBehavior.Strict);
        fooPropSetMock.Setup(_ => _(10));
        PFoo.FooPropSetInt32().Body = fooPropSetMock.Object;

        
        // Act, Assert
        Foo.FooProp = 10;
    }
}
```

About the way of the verification, there is a little difference from JustMock's example. Personally, I think that it doesn't need to verify again whether the method is called by the condition if specifying `MockBehavior.Strict`. Because the exception is thrown automatically if the method is called by unsatisfied condition.



###Mocking Internal Static Call
This example is replacing an internal static method. I think that it doesn't just leave comments, but it should verify that any exceptions aren't thrown: 
```cs
[Test]
public void Prig_should_fake_internal_static_call()
{
    using (new IndirectionsContext())
    {
        // Arrange
        PFooInternal.DoIt().Body = () => { };

        
        // Act, Assert
        Assert.DoesNotThrow(() => FooInternal.DoIt());
    }
}
```



###Mocking Static Class
This example is replacing the method of a static class. It doesn't seem that I have to explain something :)
```cs
[Test]
public void Prig_should_mock_static_class()
{
    using (new IndirectionsContext())
    {
        // Arrange
        PFooStatic.Do().Body = () => { };


        // Act, Assert
        Assert.DoesNotThrow(() => FooStatic.Do());
    }
}
```



###Mocking Current HttpContext
This is the example that replaces current HTTP context. In fact, the original procedure is only valid during HTTP request, but there is no longer limit.
```cs
[Test]
public void Prig_should_assert_mocking_http_context()
{
    using (new IndirectionsContext())
    {
        // Arrange
        var called = false;
        PHttpContext.CurrentGet().Body = () => { called = true; return null; };


        // Act
        var ret = HttpContext.Current;


        // Assert
        Assert.IsTrue(called);
    }
}
```



###Mocking Extension Methods
This is replacing an extension method. As it turned out, an extension method is an static method. So it can be replaced as same as the previous examples.
```cs
[Test]
public void Prig_should_fake_extension_method()
{
    using (new IndirectionsContext())
    {
        // Arrange
        var foo = new Bar();

        var echoMock = new Mock<IndirectionFunc<Bar, int, int>>();
        echoMock.Setup(_ => _(foo, 10)).Returns(11);
        PBarExtensions.EchoBarInt32().Body = echoMock.Object;


        // Act
        var actual = foo.Echo(10);


        // Assert
        Assert.AreEqual(11, actual);
    }
}
```
