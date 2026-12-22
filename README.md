# EXP 1 B :  ANALYSIS OF DFT WITH AUDIO SIGNAL

# AIM: 

  To analyze audio signal by removing unwanted frequency. 

# APPARATUS REQUIRED: 
   
   PC installed with SCILAB/Python. 

# PROGRAM: 

// analyze audio signal
```
clc;
clear;
clf();

// Sampling frequency
Fs = 8000;
N = 18000;

// Time and frequency vectors
t = (0:N-1)/Fs;
f = (0:N-1)*Fs/N;
d = Fs/2 - abs(f-Fs/2);

// Generate noise signal
u = zeros(1,N);
seedValue = 97;

for j = 1:N
    seedValue = modulo(16807*seedValue,2147483647);
    u(j) = seedValue/2147483647 - 0.5;
end

// Generate audio envelope
env = 0.035 + 0.190*exp(-(((t-0.45)/0.043).^2));
env = env + 0.092*exp(-(((t-0.93)/0.079).^2));
env = env + 0.024*exp(-(((t-0.71)/0.048).^2));
env = env + 0.022*exp(-(((t-0.22)/0.050).^2));
env = env + 0.009*exp(-(((t-1.28)/0.040).^2));
env = env + 0.008*(sin(2*%pi*3.45*t).^2);

// Generate coloured noise
shape = 0.12 + 2.80*exp(-(((d-450)/178).^2));
shape = shape + 1.55*exp(-(((d-2250)/735).^2));
shape = shape + 0.57*exp(-(((d-1050)/400).^2));

noisePart = real(fft(shape.*fft(u,-1),1));

// Generate audio signal
tone1 = 1.37*sin(2*%pi*(380*t+77*(t.^2)));
tone2 = 0.26*sin(2*%pi*(1240*t+12*(t.^2)));

x = env.*(tone1+tone2+1.99*noisePart)+0.014*u;

x = round(32768*0.46*x/max(abs(x)))/32768;

// DFT computation
X = fft(x,-1);

// Frequency domain filtering
Y = X;
Y((d<100) | (d>3600)) = 0;

// Inverse DFT
y = real(fft(Y,1));

// Magnitude spectrum
mag = abs(Y);

// Phase spectrum
idx = find(mag>1e-10);
ph = atan(imag(Y(idx)),real(Y(idx)));

// Peak frequency calculation
[peakValue,k] = max(abs(X(1:(floor(N/2)+1))));

// Display results
mprintf("Sampling Frequency = %d Hz\n",Fs);
mprintf("Number of Samples = %d\n",N);
mprintf("Peak Frequency = %.2f Hz\n",f(k));
mprintf("Frequency Resolution = %.4f Hz\n",Fs/N);

// Create graphical window
scf(0);
clf();

// Original noisy audio
subplot(2,2,1);
plot(t,x,"b-");
xtitle("Original Noisy Audio","Time (s)","Amplitude");

// Magnitude spectrum
subplot(2,2,2);
plot(f,mag,"k-");
xtitle("Magnitude Spectrum","Frequency (Hz)","Magnitude");

// Filtered audio
subplot(2,2,3);
plot(t,y,"k-");
xtitle("Filtered Audio","Time (s)","Amplitude");

// Phase spectrum
subplot(2,2,4);
plot(f(idx),ph,"k.");
xtitle("Phase Spectrum","Frequency (Hz)","Phase (rad)");

drawnow();

```
# OUTPUT: 

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/baa8314a-433c-46f8-bccf-a09016d662a7" />

# RESULTS
Thus, the DFT analysis of an audio signal was performed, and the original noisy audio, magnitude spectrum, filtered audio and phase spectrum were obtained.
