SignalGrapher is a light WPF project that will draw a Sine Wave of a certain Frequency/Amplitude at a specified sampling frequency. 
To do:
1. Modify scale factors for X and Y function CalculateData(), as it is currently scaled to fit. It would be better to adjust scale factors to display something more meaningful such as x number of cycles.
2. Implement Waveform functionality by applying 1.cs (Signal Generator) to the project.
3. Implement visual controls
a. Coordinate system for interacting with the polyline.
4. (Extra) Use a bitmap buffer to continuously write values from function to display, and segment it further by grid. 
5. Controls missing for FFT bin size (this would determine the number of cycles displayed).
6. (To be developed later). Cut display in half, one featuring time domain, and the right half displaying the frequency domain after the FFT algorithm is implemented.
7. (If possible with current layout. May have to be adjusted per WPF), ability to expand data alongside MainWindow, and ability to zoom in/out.