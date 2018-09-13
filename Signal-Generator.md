To use the Signal Generator currently, in Main():
1. Create new Signal<double> sig = new Signal<double>(Ti);
a. Where Ti is the time that the signal will be sampled(this should be changed later)
2. Sig.FreqAmp.Add(new Tuple<double,double,double>(60,1,0));
a. (60,1,0) = (frequency, amplitude, timeshift).
b. I created a Tuple originally to hold the information in case different signals were going to be added together to form an irregularly shaped signal. 
3. sig.Fs = 150; 
a. Sampling Frequency, it doesn't have to be this number but will determine how many data points you'll get. 
b. The signal generator functions will use the sampling frequency to take measurements and create a discrete time function.
4. sig.Triangle(sig.Fs, x); or sig.Square(sig.Fs,x); or 
sig.Sawtooth(sig.Fs, x); or sig.Sine(sig.Fs); 
a. x in Triangle, Sawtooth and Square is an integer for the number of harmonics that are going to be used to approximate the ideal shape of the wave. i.e. 50 harmonics will better approximate a square than just x=1. X=1 will just output a Sine wave according to the Fourier expansion.
5. Sig.Print() will print all the samples and related information to the console.

notes:
1. I would change WriteToFile() Streamwriter location to your own directory/text file. It will write all datapoints in Output to the text file in a formatted way.

Edit: 
1. Updated units so that they were consistent. It also does not create signals that are very pleasant to look at, but it works mathematically. Some revisions should be made for graphics.

