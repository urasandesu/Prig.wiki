Let me introduce Fakes -> Prig migration, also I take the migration explanation that is listed in the section "Migrating from commercial and open source frameworks" of the article "[Better Unit Testing with Microsoft Fakes](http://vsartesttoolingguide.codeplex.com/releases)" for example. 

Testing target was like this(I modified it a little, because some warnings were occurring): 
```cs
using System.Net;

namespace FakesMigration
{
    public class WebServiceClient
    {
        public bool CallWebService(string url)
        {
            var request = CreateWebRequest(url);
            var isValid = true;
            try
            {
                var response = request.GetResponse() as HttpWebResponse;
                isValid = HttpStatusCode.OK == response.StatusCode;
            }
            catch
            {
                isValid = false;
            }
            return isValid;
        }

        static HttpWebRequest CreateWebRequest(string url)
        {
            var request = WebRequest.Create(url) as HttpWebRequest;
            request.ContentType = "text/xml;charset=\"utf-8\"";
            request.Method = "GET";
            request.Timeout = 1000;
            request.Credentials = CredentialCache.DefaultNetworkCredentials;
            return request;
        }
    }
}
```

Personally, I can't approve the example, because it doesn't verify any inputs to the side-effect, and it doesn't contain its expected result in the test method name, and so on. Be that as it may, let's migrate it to Prig tentatively just as built successfully. Also, project's assembly references is same as the migration sample of Moles. For details, please see [its document](https://github.com/urasandesu/Prig.V2Docs/wiki/Mocking-Asynchronous-Pattern-by-Microsoft-Research-Moles).

The classes that are called "Shim" of Fakes meet to "Indirection Stub" of Prig. [By the naming rule](http://msdn.microsoft.com/en-us/library/hh708916.aspx), we can understand that the sample's classes which are used as "Shim" are `HttpWebRequest`, `WebRequest` and `HttpWebResponse`. These all classes are belonging in the assembly `System`. So, add the indirection setting from the context menu like the following image: 

[[Images/MOCKIN_tilde_2/01.AddPrigAssembly.png]]

After the indirection setting `System.v4.0.30319.v4.0.0.0.prig` is added, paste the results made by running the following commands: 
```powershell
PM> $targets = [System.Net.HttpWebRequest].GetMembers() | ? { $_ -is [System.Reflection.MethodBase] } | ? { !$_.IsAbstract } | ? { $_.DeclaringType -eq $_.ReflectedType }
PM> $targets += [System.Net.WebRequest].GetMembers() | ? { $_ -is [System.Reflection.MethodBase] } | ? { !$_.IsAbstract } | ? { $_.DeclaringType -eq $_.ReflectedType }
PM> $targets += [System.Net.HttpWebResponse].GetMembers() | ? { $_ -is [System.Reflection.MethodBase] } | ? { !$_.IsAbstract } | ? { $_.DeclaringType -eq $_.ReflectedType }
PM> $targets | pget | clip
```

`? { !$_.IsAbstract }` is a filter to exclude the methods that have no implementation, and `$_.DeclaringType -eq $_.ReflectedType` is a filter to exclude the methods overriding base methods. I applied a very rough filter to explain, but I recommended that you make minimum settings by a strict filter. Making be replaceable extra methods on more than necessary isn't a good thing, because it has far-reaching ramifications. 

If you got the build success against the pasted [Indirection Stub Setting](https://github.com/urasandesu/Prig.V2Docs/wiki/Cheat-Sheet#indirection_stub_setting), I think that you can write a test like this: 
```cs
using FakesMigration;
using NUnit.Framework;
using System.Net;
using System.Net.Prig;
using Urasandesu.Prig.Framework;

namespace FakesMigrationTest
{
    [TestFixture]
    public class WebServiceClientTest
    {
        [Test]
        public void TestThatServiceReturnsAForbiddenStatuscode()
        {
            // Use new IndirectionsContext() instead of ShimsContext.Create().
            using (new IndirectionsContext())
            {
                // Arrange 
                // Use the indirection stub which has name starting with "PProxy" against one instance.
                var requestProxy = new PProxyHttpWebRequest();
                // The indirection stubs "PProxy..." have implicit operator same as Fakes, so you can write as follows: 
                PWebRequest.CreateString().Body = uri => requestProxy;
                // Unlike Fakes, in Prig, "this" is implicitly passed as first parameter of the instance method.
                requestProxy.GetResponse().Body = this1 =>
                {
                    var responseProxy = new PProxyHttpWebResponse();
                    responseProxy.StatusCodeGet().Body = this2 => HttpStatusCode.Forbidden;
                    return responseProxy;
                };
                // Unlike Fakes, Prig tries invoking the original method by default.
                // If you want to make stubs be do-nothing, change the default behavior as follows: 
                requestProxy.ExcludeGeneric().DefaultBehavior = IndirectionBehaviors.DefaultValue;
                var client = new WebServiceClient();
                var url = "testService";
                var expectedResult = false;


                // Act 
                bool actualresult = client.CallWebService(url);


                // Assert 
                Assert.AreEqual(expectedResult, actualresult);
            }
        }
    }
}
```


By the way, about the article "Migrating from commercial and open source frameworks", I believe that the way to leave Moq untouched is easier because Fakes has no features as a [Mock Object](http://xunitpatterns.com/Mock%20Object.html), Umm... :confused:

**APPENDIX**: This example is corrected my personal unacceptable part by Moq:
```cs
using FakesMigration;
using FakesMigrationTest.FakesMigrationTestDetail;
using Moq;
using NUnit.Framework;
using System;
using System.Linq.Expressions;
using System.Net;
using System.Net.Prig;
using System.Reflection;
using Urasandesu.Prig.Delegates;
using Urasandesu.Prig.Framework;

namespace FakesMigrationTest
{
    [TestFixture]
    public class WebServiceClientTest
    {
        [Test]
        public void CallWebService_should_return_false_if_HttpStatusCode_is_Forbidden()
        {
            using (new IndirectionsContext())
            {
                // Arrange 
                var requestProxy = new PProxyHttpWebRequest();

                requestProxy.ExcludeGeneric().DefaultBehavior = IndirectionBehaviors.DefaultValue;

                var responseProxy = new PProxyHttpWebResponse();
                responseProxy.StatusCodeGet().Body = @this => HttpStatusCode.Forbidden;
                requestProxy.GetResponse().Body = @this => responseProxy;

                // To improve robustness against unintended modification, you should verify inputs to side-effects by Moq.
                // For example, the original test will pass even if you unintendedly changed the original production code 
                // var request = CreateWebRequest(url); -> var request = CreateWebRequest("Foo");.
                var webRequestMock = new Mock<IndirectionFunc<string, WebRequest>>();
                webRequestMock.Setup(_ => _(It.IsAny<string>())).Returns(requestProxy);
                PWebRequest.CreateString().Body = webRequestMock.Object;

                var client = new WebServiceClient();
                var url = "testService";


                // Act 
                var actual = client.CallWebService(url);


                // Assert
                Assert.IsFalse(actual);
                webRequestMock.Verify(_ => _(url), Times.Once());
            }
        }

        [Test]
        public void CallWebService_should_set_HttpWebRequest_to_request_textxml_content()
        {
            using (new IndirectionsContext())
            {
                // Arrange 
                // And also, you can verify whether HttpWebRequest is set intendedly if you use Moq.
                var requestProxy = new PProxyHttpWebRequest();

                var mocks = new MockRepository(MockBehavior.Default);
                mocks.Create(requestProxy.ContentTypeSetString(), _ => _.Body).Setup(_ => _(requestProxy, "text/xml;charset=\"utf-8\""));
                mocks.Create(requestProxy.MethodSetString(), _ => _.Body).Setup(_ => _(requestProxy, "GET"));
                mocks.Create(requestProxy.TimeoutSetInt32(), _ => _.Body).Setup(_ => _(requestProxy, 1000));
                mocks.Create(requestProxy.CredentialsSetICredentials(), _ => _.Body).Setup(_ => _(requestProxy, CredentialCache.DefaultNetworkCredentials));

                var responseProxy = new PProxyHttpWebResponse();
                responseProxy.StatusCodeGet().Body = @this => HttpStatusCode.OK;
                requestProxy.GetResponse().Body = @this => responseProxy;

                PWebRequest.CreateString().Body = @this => requestProxy;

                var client = new WebServiceClient();
                var url = "testService";


                // Act 
                var actual = client.CallWebService(url);


                // Assert
                Assert.IsTrue(actual);
                mocks.VerifyAll();
            }
        }
    }

    namespace FakesMigrationTestDetail
    {
        // The type annotation that specifies to Moq tends to be intrusive because it is based on a delegate.
        // If you make a extension method like the below for example, it is available that the compiler infers the type.
        public static class MockRepositoryMixin
        {
            public static Mock<TMock> Create<TZZ, TMock>(this MockRepository repo, TZZ zz, Expression<Func<TZZ, TMock>> indirection) where TMock : class
            {
                var mock = repo.Create<TMock>();
                ((PropertyInfo)((MemberExpression)indirection.Body).Member).SetValue(zz, mock.Object);
                return mock;
            }
        }
    }
}
```

Complete source code is [here](https://github.com/urasandesu/Prig.Samples.V2/tree/master/09.FakesMigration).
