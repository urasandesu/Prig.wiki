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

_unfinished ... 2014/06/22_

