Depending on a test case, you may think that "I want to call original method, and verify only the passed value", or "I want to just call indirectly at nth time". The feature for achieving it is `IndirectionsContext.ExecuteOriginal`. It is same as MS Fakes feature `ShimsContext.ExecuteWithoutShims`.

The example "I want to call original method..." is listed in the section "Validating (private) Implementation Details" of the article "[Better Unit Testing with Microsoft Fakes](http://vsartesttoolingguide.codeplex.com/releases)". Unfortunately I think it is too difficult, so let I explain it in a smaller example: 
```cs
using System;
using System.Linq;
using System.Collections.Generic;
using UntestableLibrary;

namespace program1.MyLibrary
{
    public class Village
    {
        public Village()
        {
            var r = new Random(DateTime.Now.Second);    // !?!?!?!?!?!?
            var count = r.Next(100);
            for (int i = 0; i < count; i++)
                m_ricePaddies.Add(new RicePaddy(i, r));

            for (int i = 0; i < count; i++)
            {
                for (int j = i + 1; j < count; j++)
                {
                    var distance = r.Next(100);
                    m_roads.Add(new FarmRoad(m_ricePaddies[i], m_ricePaddies[j], distance));
                    m_roads.Add(new FarmRoad(m_ricePaddies[j], m_ricePaddies[i], distance));
                }
            }
        }
...(snip)...
```
Village object generates RicePaddy objects less than 100 and FarmRoad objects that link them randomly in the constructor. In addition, the distance between RicePaddy objects is set to FarmRoad object.  
...Hmm, is it little strange? When viewed on initializing Random object, the default constructor is not used, but the constructor that Seed is passed is used purposely, then `DateTime.Now.Second` is passed to it. This will easily get same Seed, so many Village objects will be generated, but they will have same value!

Well, I believe that the reviewer doesn't reject even if you correct extemporaneously the program of this scale. However, the correction that protects existing behavior of the code against unintended changes via automated testing is more reliable, isn't it? --- the difficulty in the article of Fakes is perhaps purpose to bring effect into view, I think :)

Automated test example is like below: 
```cs
...(snip)...
        [Test]
        public void Constructor_shall_not_call_within_short_timeframe_to_generate_unique_information()
        {
            using (new IndirectionsContext())
            {
                // Arrange
                var seeds = new HashSet<int>();
                PRandom.Constructor.Body = (@this, seed) =>
                {
                    IndirectionsContext.ExecuteOriginal(() =>
                    {
                        var ctor = typeof(Random).GetConstructor(new[] { typeof(int) });
                        ctor.Invoke(@this, new object[] { seed });
                    });
                    seeds.Add(seed);
                };
                new Random();  // preparing JIT
                seeds.Clear();


                // Act
                var vil1 = new Village();
                Thread.Sleep(TimeSpan.FromSeconds(1));
                var vil2 = new Village();

                
                // Assert
                Assert.AreEqual(2, seeds.Count);
            }
        }
...(snip)...
```
Stubbing time hasn't been optimized yet, so you have to prepare JIT unlike in the case of the Fakes example(such as `new Random();`). In addition, calling method in a short span of time is difficult(such as `Thread.Sleep(TimeSpan.FromSeconds(1));`). However, the intent that is same as the Fakes example can be expressed in the above example.

After you protect its behavior via automated testing, let's confirm test failure by comment out the parts of the test `Thread.Sleep(TimeSpan.FromSeconds(1));`. This will guarantee to correct the bug reliably! --- Oh, that reminds me. You will find immediately that the idea that uses `Environment.TickCount`(default constructor) can't pass the test. Actually, [this counter is much less accurate](http://stackoverflow.com/questions/243351/environment-tickcount-vs-datetime-now). It is a seemingly easy example, but it has pitfalls in fact ;)




_unfinished ... 2014/06/23_

