# EXP 1 B :  ANALYSIS OF DFT WITH AUDIO SIGNAL

# AIM: 

  To analyze audio signal by removing unwanted frequency. 

# APPARATUS REQUIRED: 
   
   PC installed with SCILAB/Python. 

# PROGRAM: 

// analyze audio signal 
clc;
clear;
close;

[x,Fs] = wavread("C:\Users\velan\Downloads\dtsp.wav\0dB\dtsp.wav.wav");

if size(x,2) == 2 then x = (x(:,1) + x(:,2))/2;
end

N = length(x);

t = (0:N-1)/Fs;

X = fft(x, -1);
mag = abs(X);
phase = atan(imag(X), real(X));

f = (0:N-1)*Fs/N;

subplot(2,2,1);
plot(t, x);
xlabel("Time (s)");
ylabel("Amplitude");
title("Original Noisy Audio");

subplot(2,2,2);
plot2d3(f, mag);
xlabel("Frequency (Hz)");
ylabel("Magnitude");
title("Magnitude Spectrum");

H = zeros(N,1); 
cutoff = 1000; 
k = floor(cutoff*N/Fs);

H(k+2:N-k) = 0;

Y = X;

y = real(fft(Y,1));

subplot(2,2,3);
plot2d3(t, y);
xlabel("Time (s)"); 
ylabel("Amplitude"); 
title("Filtered Audio");

subplot(2,2,4);
plot2d3(f, phase);
xlabel("Frequency (Hz)"); 
ylabel("Phase (rad)"); 
title("Phase Spectrum");

sound(y, Fs);

wavwrite(y, Fs, "Filtered_Audio.wav");

disp("Filtered audio saved as Filtered_Audio.wav");

# OUTPUT: 

<img width="763" height="722" alt="image" src="https://github.com/user-attachments/assets/b2c13900-19b3-4141-ba94-94575d930ac5" />


# RESULTS

The discrete fourier transform analysis of the audio signal was successfully completed and the unwanted frequency were effectively removed.
