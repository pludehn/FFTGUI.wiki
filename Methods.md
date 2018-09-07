I uploaded an example program for a signal program in test. In it you can add the number of samples you want (1 sample/sec), and the frequencies for the constituent signals. It's only implementing a sine wave at the moment.
So, y = A * Sin(2 * pi * f1 * t) + A * Sin(2 * pi * f2 * t) + ...etc
1. using System.Numerics;
   using System.Collections.Generic;

System.Numerics uses the <Complex> class which lets you do complex arithmetic, which I thought was useful. Though I did not add it to the example in test.

System.Collections.Generic has List<T>, which I used instead of arrays.

I figured with an example program like this, when we decompose the resultant signal into its' frequencies components, we can pretty easily verify the output considering we made it.







---------prev:

-
2: Should first refer to some of the standard algorithm methods (Cooley-Tukey with Danielson-Lanczos, Prime-factor, etc..) to get a general idea. Code should be similar in time complexity, but can be our own implementation in C#. 
Important is that in addition we'll be integrating graphics with the algorithm; should focus on this and ease of use (instead of trying to rival speed of algorithm, etc). 
3: C#? 


4. What's the timeline?
5. Can implement graphics after the algorithm is finished. But before/during, should we include a way to create multiple different simple signals to be computed by the FFT?
6. Way to read signal information from file type, write to. 

4. I was thinking maybe a month or so for the timeline? what do you think?
5. C# works for me. So are we going to use a framework like .net? or something else?
6. From what I've read openGL is best for c or c++ unless we do something like this https://www.codeproject.com/Articles/749543/OpenGL-in-NET-Getting-Started

->7. I think that's reasonable. 
->8. I don't have a great understanding of it at the moment, but I think it's worth looking at.
->9. I saw that, it looked like it would be straightforward to implement in C# compared to C/C++. I think it'd be a good idea.

10. How should we divide the programming? I'd like to have some code to construct and represent signals which we could then pass into the FFT, possibly before we start on the actual FFT algorithm.
11. Working with complex DFT would make for a better program than just the real DFT, I believe. what's your opinion?

12. I've been reading what this guy did and we can use this as a starting point possibly?
https://www.nayuki.io/page/how-to-implement-the-discrete-fourier-transform

->12. I didn't know that C# had support for complex numbers, that would make our job a lot easier. I read through some other articles that provided a pretty good explanation of some processes. For the complex DFT, summary was: 1. Two separate containers N in length (where N is the number of data points of the original signal). The gist was to reduce the signal through interlaced decomposition individual components; they were calling this reverse binary indexing. Basically it mirrors the bits around a center point. 2. Most algorithms reduced time spent calculating the FFT by reducing it to either two, or three for loops, for those I've seen, (article you posted has two, but I think this is only computing the real DFT; the complex DFT is something similar but still altogether seperate than a real DFT that accounts for imaginary components). The end result in the frequency domain is an array of length N, where 0 to N-1 are the real frequency components, N-1 to N are the negative frequency components. Something similar to that, I'll do a more formal write up of the process over the weekend. 3. Assuming 1 and 2 provide most of what we need to calculate the FFT, convert to Polar for graphics (if that's better with OpenGL, I haven't used it).

http://www.dspguide.com/CH8.PDF, chapters 8,12, and 31 are all really good reads for this. they give some examples but it's based in fortran, but is still a good view of the logic flow in my opinion.

