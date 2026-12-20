# EXP 1 B :  ANALYSIS OF DFT WITH AUDIO SIGNAL

# AIM: 

  To analyze audio signal by removing unwanted frequency. 

# APPARATUS REQUIRED: 
   
   PC installed with SCILAB/Python. 

# PROGRAM: 

```
clc;
clear;

disp("Starting Audio DFT");

// Generate audio signal
Fs = 8000;
t = (0:Fs-1)/Fs;

x = 0.6*sin(2*%pi*440*t) + 0.3*sin(2*%pi*1000*t + %pi/4);

N = length(x);

// Compute DFT using FFT
X = fft(x,-1);

// Frequency axis
k = 0:floor(N/2);
f = k*Fs/N;
Y = X(k+1);

// Magnitude spectrum
A = abs(Y)/N;
A(2:$-1) = 2*A(2:$-1);

// Phase spectrum
[peak,p] = max(A);
idx = find(A >= 0.01*peak);

phi = zeros(1,length(A));
phi(idx) = atan(imag(Y(idx)),real(Y(idx)));

// Display output
disp("Sampling Frequency");
disp(Fs);

disp("Number of Samples");
disp(N);

disp("Dominant Frequency");
disp(f(p));

disp("Detected Frequencies");
disp(f(idx));

disp("Magnitude");
disp(A(idx));

disp("Phase in radians");
disp(phi(idx));

// Create graphics window
scf(0);
clf();

// Input audio signal
subplot(3,1,1);
plot(t(1:161),x(1:161));
xlabel("Time (seconds)");
ylabel("Amplitude");
title("Input Audio Signal");
xgrid();

// Magnitude spectrum
subplot(3,1,2);
plot(f,A);
xlabel("Frequency (Hz)");
ylabel("Magnitude");
title("Magnitude Spectrum");
xgrid();

// Phase spectrum
subplot(3,1,3);
plot2d3(f',phi');
xlabel("Frequency (Hz)");
ylabel("Phase (radians)");
title("Phase Spectrum");
xgrid();

drawnow();
show_window();

```

# OUTPUT: 
<img width="1907" height="1197" alt="image" src="https://github.com/user-attachments/assets/2250434c-ac73-4fcc-a56a-82c62fdb28b7" />


# RESULTS
The discrete fourier transform analysis of the audio signal was successfully completed and the unwanted frequency were effectively removed.
