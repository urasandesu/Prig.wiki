This is one of the series that implements the samples that are in the official documents of JustMock, part 2. Let's migrate [Sealed Mocking samples](http://www.telerik.com/help/justmock/advanced-usage-sealed-mocking.html) to Prig.

In this sample, I employ the configuration that is added multiple projects to one solution because these are series(see also [Final Mocking](https://github.com/urasandesu/Prig/wiki/Final-Mocking-by-Telerik-JustMock), [Static Mocking](https://github.com/urasandesu/Prig/wiki/Static-Mocking-by-Telerik-JustMock)). Let me continue explanation with Package Manager Console and PowerShell in the same way as the previous example [Final Mocking](https://github.com/urasandesu/Prig/wiki/Final-Mocking-by-Telerik-JustMock). Each used commands were explained in the previous example, so for more details, please see also it. 

Now, let's make indirection stub settings: 
```powershell
PM>  dir


    Directory: C:\Users\Akira\Documents\Visual Studio 2013\Projects\JustMockMigrationDemo


Mode                LastWriteTime     Length Name
----                -------------     ------ ----
d----        2014/09/17     19:34            FinalMockingMigration
d----        2014/09/23     16:55            FinalMockingMigrationTest
d----        2014/09/25      6:13            packages
d----        2014/09/16     20:32            SealedMockingMigration
d----        2014/09/16     20:34            SealedMockingMigrationTest
d----        2014/09/16     20:37            StaticMockingMigration
d----        2014/09/21     11:35            StaticMockingMigrationTest
-a---        2014/09/16      6:31       3665 JustMockMigrationDemo.sln


PM>  cd .\SealedMockingMigration\bin\Debug
PM>  dir


    Directory: C:\Users\Akira\Documents\Visual Studio 2013\Projects\JustMockMigrationDemo\SealedMockingMigration\bin\Debug


Mode                LastWriteTime     Length Name
----                -------------     ------ ----
-a---        2014/09/25      6:18       5120 SealedMockingMigration.exe
-a---        2014/09/16      6:31        189 SealedMockingMigration.exe.config
-a---        2014/09/25      6:18      13824 SealedMockingMigration.pdb


PM>  padd -af (dir .\SealedMockingMigration.exe).FullName
PM>

```

Ah... does anyone claim? "Oh, my god! I didn't set the target test project as `Default project: `! The setting was added to unintended place!!!!"

Unfortunately, Prig doesn't support such command removing it. I'm sorry for bothering you, but you have to revert *.csproj manually. Like the following image, remove all tags `Reference`, `None`, `PreBuildEvent` that are matched to `\.prig"`: 

<a href="https://github.com/urasandesu/Prig/wiki/Images/SEALED~1/01.SearchIndStubSettingsInCsproj.png"><img src="https://github.com/urasandesu/Prig/wiki/Images/SEALED~1/01.SearchIndStubSettingsInCsproj.png" height="70%" width="70%" /></a>

<a href="https://github.com/urasandesu/Prig/wiki/Images/SEALED~1/02.ResultsOfIndStubSettingsInCsproj.png"><img src="https://github.com/urasandesu/Prig/wiki/Images/SEALED~1/02.ResultsOfIndStubSettingsInCsproj.png" height="70%" width="70%" /></a>

<a href="https://github.com/urasandesu/Prig/wiki/Images/SEALED~1/03.RemoveIndStubSettingsFromCsproj.png"><img src="https://github.com/urasandesu/Prig/wiki/Images/SEALED~1/03.RemoveIndStubSettingsFromCsproj.png" height="70%" width="70%" /></a>

I strongly recommend you perform the work under a revision control software like Git :P


Next step is to narrow target methods by PowerShell. Once you are used to it, you can the work all at once: 
```powershell
PS> $pwd

Path
----
C:\Users\Akira\Documents\Visual Studio 2013\Projects\JustMockMigrationDemo\SealedMockingMigration\bin\Debug


PS> powershell
Windows PowerShell
Copyright (C) 2013 Microsoft Corporation. All rights reserved.

PS> ipmo "C:\Users\Akira\Documents\Visual Studio 2013\Projects\JustMockMigrationDemo\packages\Prig.0.0.0-alpha9\tools\Urasandesu.Prig"
PS> dir


    Directory: C:\Users\Akira\Documents\Visual Studio 2013\Projects\JustMockMigrationDemo\SealedMockingMigration\bin\Debug


Mode                LastWriteTime     Length Name
----                -------------     ------ ----
-a---        2014/09/27      6:45       5120 SealedMockingMigration.exe
-a---        2014/09/16      6:31        189 SealedMockingMigration.exe.config
-a---        2014/09/27      6:45      17920 SealedMockingMigration.pdb


PS> $asmInfo = [System.Reflection.Assembly]::LoadFrom((dir .\SealedMockingMigration.exe).FullName)
PS> $asmInfo.GetTypes()

IsPublic IsSerial Name                                     BaseType
-------- -------- ----                                     --------
True     False    FooSealed                                System.Object
True     False    FooSealedInternal                        System.Object
True     False    IFoo
True     False    Foo                                      System.Object
False    False    Program                                  System.Object


PS> $asmInfo.GetTypes() | pfind

Method
------
Int32 Echo(Int32)
Void .ctor()
Int32 Echo(Int32)
Void .ctor()
Void Execute()
Void SealedMockingMigration.IFoo.Execute(Int32)
Void .ctor()
Void Main(System.String[])
Void .ctor()


PS> $asmInfo.GetTypes() | pfind | pget | clip
PS> exit
PS>

```


In this case, I try using the command `pfind`(`Find-IndirectionTarget`) that fades into the background [since the example Moles](https://github.com/urasandesu/Prig/wiki/Mocking-Asynchronous-Pattern-by-Microsoft-Research-Moles). In fact, this command has already contained the rough filter that is applied by the standard Reflection API until the previous examples, so the step can be simplified like the above. Then, go back Visual Studio, paste to `SealedMockingMigration.v4.0.30319.v1.0.0.0.prig` as same as the previous. Is the build successful? OK. Let's migrate actually!


###Assert Final Method Call on a Sealed Class
Let's replace the final method of a sealed class: 
```cs
[Test]
public void Prig_should_assert_final_method_call_on_a_sealed_class()
{
    using (new IndirectionsContext())
    {
        // Arrange
        PFooSealed.EchoInt32().Body = (@this, arg1) => 10;

        
        // Act
        var actual = new FooSealed().Echo(1);

        
        // Assert
        Assert.AreEqual(10, actual);
    }
}
```

When not replacing only one instance, I think that using `P<original class name>` is easier than using `PProxy<original class name>`.



###Create Mock for Sealed Class with Internal Constructor
By the way, do you worry that the constructor of the replacing type is non-public?
```cs
[Test]
public void Prig_should_create_mock_for_a_sealed_class_with_internal_constructor()
{
    using (new IndirectionsContext())
    {
        // Arrange
        var fooProxy = new PProxyFooSealedInternal();
        fooProxy.EchoInt32().Body = (@this, arg1) => 10;
        var foo = (FooSealedInternal)fooProxy;


        // Act
        var actual = foo.Echo(1);


        // Assert
        Assert.AreEqual(10, actual);
    }
}
```

Sure! No problem.



###Create Mock for Sealed Class with Interface
This is the behavior used an interface. First, a direct call is here: 
```cs
[Test]
public void Prig_should_assert_call_on_void()
{
    using (new IndirectionsContext())
    {
        // Arrange
        var called = false;
        PFoo.Execute().Body = @this => called = true;


        // Act
        new Foo().Execute();
        
        
        // Assert
        Assert.IsTrue(called);
    }
}
```

Next, calling through an interface is the below: 
```cs
[Test]
public void Prig_should_assert_call_on_void_through_an_interface()
{
    using (new IndirectionsContext())
    {
        // Arrange
        var called = false;
        PFoo.Execute().Body = @this => called = true;
        var foo = new Foo();


        // Act
        var iFoo = (IFoo)foo;
        iFoo.Execute();


        // Assert
        Assert.IsTrue(called);
    }
}
```

Furthermore, this is the case of explicit implemented interface. About that, it seems that JustMock doesn't prepare any examples. So let me explain it just in case.
```cs
[Test]
public void Prig_should_assert_call_on_void_through_an_explict_implemented_interface()
{
    using (new IndirectionsContext())
    {
        // Arrange
        var called = false;
        PFoo.SealedMockingMigrationIFooExecuteInt32().Body = (@this, arg1) => called = true;
        var foo = new Foo();


        // Act
        var iFoo = (IFoo)foo;
        iFoo.Execute(1);


        // Assert
        Assert.IsTrue(called);
    }
}
```

When replacing an explicit implemented interface, if you just note that the indirection stub has special name, then it is all right. The nomal name is just `<indirection stub name for the method>`, but this name is `<namespace>` + `<indirection stub name for the interface>` + `<indirection stub name for the method>`.