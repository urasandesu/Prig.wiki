This is one of the series that implements the samples that are in the official documents of JustMock, part 2. Let's migrate [Sealed Mocking samples](http://www.telerik.com/help/justmock/advanced-usage-sealed-mocking.html) to Prig.

In this sample, I employ the configuration that is added multiple projects to one solution because these are series(see also [Final Mocking](https://github.com/urasandesu/Prig.V2Docs/wiki/Final-Mocking-by-Telerik-JustMock), [Static Mocking](https://github.com/urasandesu/Prig.V2Docs/wiki/Static-Mocking-by-Telerik-JustMock)). Let me continue explanation with Package Manager Console and PowerShell in the same way as the previous example [Final Mocking](https://github.com/urasandesu/Prig.V2Docs/wiki/Final-Mocking-by-Telerik-JustMock). Each used commands were explained in the previous example, so for more details, please see also it. 

Now, let's make [Stub Settings File](https://github.com/urasandesu/Prig.V2Docs/wiki/Cheat-Sheet#stub_settings_file): 

[[Images/SEALED_tilde_1/01.AddPrigAssembly.png]]

Ah... does anyone claim? "Oh, my god! I mistakenly selected target assembly!! The setting was added to unintended place!!!!"

Please calm down. Prig supports removing such assembly :relieved:  
For example, let's suppose you have added the indirection settings for Moq mistakenly. In this case, just right click the indirection settings file and select `Remove Prig Assembly` menu: 

[[Images/SEALED_tilde_1/02.RemovePrigAssembly.png]]


This time, did you succeed? OK :ok_hand: Next step is to narrow target methods by PowerShell. I think you are used to it once, you can the work all at once: 

[[Images/SEALED_tilde_1/05.EditPrigIndirectionSettings.png]]

```powershell
PS 10.JustMockMigration> $TargetReferencedAssembly.GetTypes()

IsPublic IsSerial Name                                     BaseType
-------- -------- ----                                     --------
True     False    FooSealed                                System.Object
True     False    FooSealedInternal                        System.Object
True     False    IFoo
True     False    Foo                                      System.Object
False    False    Program                                  System.Object


PS 10.JustMockMigration> $TargetReferencedAssembly.GetTypes() | pfind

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


PS 10.JustMockMigration> $TargetReferencedAssembly.GetTypes() | pfind | pget | clip
PS 10.JustMockMigration> exit

```


In this case, I try using the command `pfind`(`Find-IndirectionTarget`) that fades into the background [since the example Moles](https://github.com/urasandesu/Prig.V2Docs/wiki/Mocking-Asynchronous-Pattern-by-Microsoft-Research-Moles). In fact, this command has already contained the rough filter that is applied by the standard Reflection API until the previous examples, so the step can be simplified like the above. Then, go back Visual Studio, paste to `SealedMockingMigration.v4.0.30319.v1.0.0.0.prig` as same as the previous. Is the build successful? OK. Let's migrate actually!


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

When replacing an explicit implemented interface, you just note that [Indirection Stub](https://github.com/urasandesu/Prig.V2Docs/wiki/Cheat-Sheet#indirection_stub) has special name. The normal name is just `<Indirection Stub name for the method>`, but this name is `<namespace>` + `<Indirection Stub name for the interface>` + `<Indirection Stub name for the method>`.

Complete source code is [here](https://github.com/urasandesu/Prig.Samples.V2/tree/master/10.JustMockMigration).
