I uploaded an example program for a signal program in test. In it you can add the number of samples you want (1 sample/sec), and the frequencies for the constituent signals. It's only implementing a sine wave at the moment.
So, y = A * Sin(2 * pi * f1 * t) + A * Sin(2 * pi * f2 * t) + ...etc
1. using System.Numerics;
   using System.Collections.Generic;

System.Numerics uses the <Complex> class which lets you do complex arithmetic, which I thought was useful. Though I did not add it to the example in test.

System.Collections.Generic has List<T>, which I used instead of arrays.

I figured with an example program like this, when we decompose the resultant signal into its' frequencies components, we can pretty easily verify the output considering we made it.