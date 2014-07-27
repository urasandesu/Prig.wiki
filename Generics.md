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

At first, Village - is [same as this](https://github.com/urasandesu/Prig/wiki/Calling-Original-Method) - is appeared again as the sample of a generic type. This test case confirms the internal state of the method `GetShortestRoute` that gets the shortest paths between the specified RicePaddy's list. It hijacks `Random.Next(int)`, so generated RicePaddy and FarmRoad will be always connected by a certain number and distance. The image becomes like the below:  
[[Images/Generics/01.Rice-paddies-and-farm-roads.png]]

`GetShortestRoute` method gets the paths by Dijkstra's algorithm, so "The path to the nearest RicePaddy that has not been investigated yet in the group of RicePaddy that can reach from another RicePaddy" is added to local variable `handled` every time calculation. Therefore, if you hijack the generic type's method `List<T>.Add(T)` and the parameter is intended, you can confirm the internal state. `Assert.AreEqual(n, considerations[i].Identifier);` validates that. As shown by the above image(D is "Distance"), 

1. **START** RicePaddy 2 => 0(D: 4), 2 => 1(D: 1), 2 => 3(D: 7) will be investigated, then go to RicePaddy 1.
2. RicePaddy 1 => 0(D: 2), 1 => 2(investigated), 1 => 3(D: 6) will be investigated, then go to RicePaddy 0.
3. RicePaddy 0 => 1(investigated), 0 => 2(investigated), 0 => 3(D: 3) will be investigated, then goto RicePaddy 3.
4. RicePaddy 3 will be investigated, then all paths have been investigated. So, the calculation is finished. **END**

the calculation will perform. Expected RicePaddy in `considerations` should be RicePaddy 2 => RicePaddy 1 => RicePaddy 0 => RicePaddy 3 as the test shows.


_unfinished ... 2014/06/30_

