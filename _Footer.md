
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

