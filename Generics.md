If you wonder that "How do I hijack a generic type or a generic method?", I will introduce the way of that by Prig --- Fortunately, this feature is supported by MS Fakes(but I think it is a little hard to understand). For more details, please see this article: [James Dibble - Blog - Microsoft Fakes Part Two](http://www.jdibble.co.uk/blog/2014/6/26/microsoft-fakes-part-two)

OK, I will describe the feel of the indirection for a generic type and a generic method: 
```cs
using System;
using System.Linq;
using System.Collections.Generic;
using UntestableLibrary;

namespace program1.MyLibrary
{
    public class Village
    {
        ...(snip)...
        public Route GetShortestRoute(RicePaddy start, RicePaddy end)
        {
            if (!m_shortestRoutesMap.ContainsKey(start))
                m_shortestRoutesMap[start] = CalculateShortestRoutes(start);
            return m_shortestRoutesMap[start][end];
        }

        // We will get the shortest path between the begin RicePaddy and the end RicePaddy by Dijkstra's algorithm.
        Dictionary<RicePaddy, Route> CalculateShortestRoutes(RicePaddy start)
        {
            var shortestRoutes = new Dictionary<RicePaddy, Route>();
            var handled = new List<RicePaddy>();

            foreach (var ricePaddy in m_ricePaddies)
            {
                shortestRoutes.Add(ricePaddy, new Route(ricePaddy.Identifier));
            }

            shortestRoutes[start].TotalDistance = 0;

            while (handled.Count != m_ricePaddies.Count)
            {
                var shortestRicePaddies = shortestRoutes.OrderBy(_ => _.Value.TotalDistance).Select(_ => _.Key).ToArray();

                var processing = default(RicePaddy);
                foreach (var ricePaddy in shortestRicePaddies)
                {
                    if (!handled.Contains(ricePaddy))
                    {
                        if (shortestRoutes[ricePaddy].TotalDistance == int.MaxValue)
                            return shortestRoutes;
                        processing = ricePaddy;
                        break;
                    }
                }

                var selectedRoads = m_roads.Where(_ => _.A == processing);

                foreach (var road in selectedRoads)
                {
                    if (shortestRoutes[road.B].TotalDistance > road.Distance + shortestRoutes[road.A].TotalDistance)
                    {
                        var roads = shortestRoutes[road.A].Roads.ToList();
                        roads.Add(road);
                        shortestRoutes[road.B].Roads = roads;
                        shortestRoutes[road.B].TotalDistance = road.Distance + shortestRoutes[road.A].TotalDistance;
                    }
                }
                handled.Add(processing);
            }

            return shortestRoutes;
        }
    }
}
```

```cs
    ...(snip)...
        [Test]
        public void GetShortestRoute_should_consider_routes_in_order_from_small_distance()
        {
            using (new IndirectionsContext())
            {
                // Arrange
                var slot = 0;
                var numAndDistances = new[] { 4, 2, 4, 3, 1, 6, 7 };
                PRandom.Next_int().Body = (@this, maxValue) => numAndDistances[slot++];

                var vil = new Village();

                var considerations = new List<RicePaddy>();
                PList<RicePaddy>.Add().Body = (@this, item) => 
                {
                    IndirectionsContext.ExecuteOriginal(() =>
                    {
                        considerations.Add(item);
                        @this.Add(item);
                    });
                };


                // Act
                var result = vil.GetShortestRoute(vil.RicePaddies.ElementAt(2), vil.RicePaddies.ElementAt(0));

                
                // Assert
                Assert.AreEqual(3, result.TotalDistance);
                Assert.AreEqual(4, considerations.Count);
                Assert.AreEqual(2, considerations[0].Identifier);
                Assert.AreEqual(1, considerations[1].Identifier);
                Assert.AreEqual(0, considerations[2].Identifier);
                Assert.AreEqual(3, considerations[3].Identifier);
            }
        }
    ...(snip)...
```

At first, Village - is [same as this](https://github.com/urasandesu/Prig.V2Docs/wiki/Calling-Original-Method) - is appeared again as the sample of a generic type. This test case confirms the internal state of the method `GetShortestRoute` that gets the shortest paths between the specified RicePaddy's list. It hijacks `Random.Next(int)`, so generated RicePaddy and FarmRoad will be always connected by a certain number and distance. The image becomes like the below:  
[[Images/Generics/01.Rice-paddies-and-farm-roads.png]]

`GetShortestRoute` method gets the paths by Dijkstra's algorithm, so "The path to the nearest RicePaddy that has not been investigated yet in the group of RicePaddy that can reach from another RicePaddy" is added to local variable `handled` every time calculation. Therefore, if you hijack the generic type's method `List<T>.Add(T)` and the parameter is intended, you can confirm the internal state. `Assert.AreEqual(n, considerations[i].Identifier);` validates that. As shown by the above image(D is "Distance"), 

1. **START** RicePaddy 2 => 0(D: 4), 2 => 1(D: 1), 2 => 3(D: 7) will be investigated, then go to RicePaddy 1.
2. RicePaddy 1 => 0(D: 2), 1 => 2(investigated), 1 => 3(D: 6) will be investigated, then go to RicePaddy 0.
3. RicePaddy 0 => 1(investigated), 0 => 2(investigated), 0 => 3(D: 3) will be investigated, then goto RicePaddy 3.
4. RicePaddy 3 will be investigated, then all paths have been investigated. So, the calculation is finished. **END**

the calculation will perform. Expected RicePaddy in `considerations` should be RicePaddy 2 => RicePaddy 1 => RicePaddy 0 => RicePaddy 3 as the test shows.

Next, let's me explain against a generic method. The target is [here](https://github.com/urasandesu/Prig.V2Docs/blob/master/UntestableLibrary/ULConfigurationManager.cs) - Well, I seem it has fucking interface, because it coerces my class to be unsolicited tight coupling. In the first place, can someone tell me how did the class owner test it? Imagine that you will need to use it... :( 

I'm sorry, but I arranged the example:
```cs
using System;
using UntestableLibrary;

namespace program1.MyLibrary
{
    public static class LifeInfo
    {
        ...(snip)...
        public static bool IsTodayHoliday()
        {
            var dayOfWeek = DateTime.Today.DayOfWeek;
            var holiday = ULConfigurationManager.GetProperty<DayOfWeek>("Holiday", DayOfWeek.Sunday);
            switch (holiday)
            {
                case DayOfWeek.Sunday:
                    return dayOfWeek == DayOfWeek.Saturday || dayOfWeek == DayOfWeek.Sunday;
                case DayOfWeek.Monday:
                    return dayOfWeek == DayOfWeek.Sunday || dayOfWeek == DayOfWeek.Monday;
                case DayOfWeek.Tuesday:
                    return dayOfWeek == DayOfWeek.Monday || dayOfWeek == DayOfWeek.Tuesday;
                case DayOfWeek.Wednesday:
                    return dayOfWeek == DayOfWeek.Tuesday || dayOfWeek == DayOfWeek.Wednesday;
                case DayOfWeek.Thursday:
                    return dayOfWeek == DayOfWeek.Wednesday || dayOfWeek == DayOfWeek.Thursday;
                case DayOfWeek.Friday:
                    return dayOfWeek == DayOfWeek.Thursday || dayOfWeek == DayOfWeek.Friday;
                case DayOfWeek.Saturday:
                    return dayOfWeek == DayOfWeek.Friday || dayOfWeek == DayOfWeek.Saturday;
                default:
                    return dayOfWeek == DayOfWeek.Saturday || dayOfWeek == DayOfWeek.Sunday;
            }
        }
    }
}
```

Oh, nooooooo....  
The specification is probably "a set day and the previous day are holiday". Unfortunately, it is expressed by switch and if statements honestly. In addition, the cyclomatic complexity is over 16, so it smells bad... If you meet the code like this in fact, you probably say "Can I refactor the code?" and begin to search its test code --- Get real. Do you really believe the developer who writes such code writes test code?

Fortunately, when introducing Prig, it is just eligible sample. **"Let them write test code"**: 
```cs
using NUnit.Framework;
using program1.MyLibrary;
using System;
using System.Collections;
using System.Diagnostics;
using System.Prig;
using UntestableLibrary.Prig;
using Urasandesu.Prig.Framework;

namespace Test.program1.MyLibraryTest
{
    [TestFixture]
    public class LifeInfoTest
    {
        ...(snip)...
        [Test]
        [TestCaseSource(typeof(IsTodayHolidayTestSource), "TestCases")]
        public bool IsTodayHoliday_should_consider_a_set_day_and_the_previous_day_as_holiday(DateTime today, DayOfWeek holiday)
        {
            using (new IndirectionsContext())
            {
                // Arrange
                PDateTime.TodayGet.Body = () => today;
                PULConfigurationManager.GetProperty<DayOfWeek>.Body = (key, defaultValue) => holiday;

                // Act, Assert
                return LifeInfo.IsTodayHoliday();
            }
        }

        class IsTodayHolidayTestSource
        {
            public static IEnumerable TestCases
            {
                get
                {
                    yield return new TestCaseData(new DateTime(2013, 11, 16), DayOfWeek.Sunday).Returns(true);
                    yield return new TestCaseData(new DateTime(2013, 11, 17), DayOfWeek.Sunday).Returns(true);
                    yield return new TestCaseData(new DateTime(2013, 11, 18), DayOfWeek.Sunday).Returns(false);

                    yield return new TestCaseData(new DateTime(2013, 11, 17), DayOfWeek.Monday).Returns(true);
                    yield return new TestCaseData(new DateTime(2013, 11, 18), DayOfWeek.Monday).Returns(true);
                    yield return new TestCaseData(new DateTime(2013, 11, 19), DayOfWeek.Monday).Returns(false);

                    yield return new TestCaseData(new DateTime(2013, 11, 18), DayOfWeek.Tuesday).Returns(true);
                    yield return new TestCaseData(new DateTime(2013, 11, 19), DayOfWeek.Tuesday).Returns(true);
                    yield return new TestCaseData(new DateTime(2013, 11, 20), DayOfWeek.Tuesday).Returns(false);

                    yield return new TestCaseData(new DateTime(2013, 11, 19), DayOfWeek.Wednesday).Returns(true);
                    yield return new TestCaseData(new DateTime(2013, 11, 20), DayOfWeek.Wednesday).Returns(true);
                    yield return new TestCaseData(new DateTime(2013, 11, 21), DayOfWeek.Wednesday).Returns(false);

                    yield return new TestCaseData(new DateTime(2013, 11, 20), DayOfWeek.Thursday).Returns(true);
                    yield return new TestCaseData(new DateTime(2013, 11, 21), DayOfWeek.Thursday).Returns(true);
                    yield return new TestCaseData(new DateTime(2013, 11, 22), DayOfWeek.Thursday).Returns(false);

                    yield return new TestCaseData(new DateTime(2013, 11, 21), DayOfWeek.Friday).Returns(true);
                    yield return new TestCaseData(new DateTime(2013, 11, 22), DayOfWeek.Friday).Returns(true);
                    yield return new TestCaseData(new DateTime(2013, 11, 23), DayOfWeek.Friday).Returns(false);

                    yield return new TestCaseData(new DateTime(2013, 11, 22), DayOfWeek.Saturday).Returns(true);
                    yield return new TestCaseData(new DateTime(2013, 11, 23), DayOfWeek.Saturday).Returns(true);
                    yield return new TestCaseData(new DateTime(2013, 11, 24), DayOfWeek.Saturday).Returns(false);

                    yield return new TestCaseData(new DateTime(2013, 11, 23), (DayOfWeek)99).Returns(true);
                    yield return new TestCaseData(new DateTime(2013, 11, 24), (DayOfWeek)99).Returns(true);
                    yield return new TestCaseData(new DateTime(2013, 11, 25), (DayOfWeek)99).Returns(false);
                }
            }
        }
    }
}
```

What? You feel with anxiety yet, because you don't know whether the code coverage will be satisfied? Hmm,... OK. To achieve it, I'll introduce the final feature, [Profilers Chain](https://github.com/urasandesu/Prig.V2Docs/wiki/Profilers-Chain)!

