# EXP 1 A : COMPUTATION OF DFT USING DIRECT AND FFT

# AIM: 

# To Obtain DFT and FFT of a given sequence in SCILAB. 

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 
```
clc;
clear;
close;

// DISCRETE FOURIER TRANSFORM USING DIRECT METHOD

// Input signal
x = [2 4 6 8 10 12 14 16];

N = length(x);

// Initialize DFT
X = zeros(1,N);

// DFT Calculation
for k = 0:N-1
    for n = 0:N-1
        X(k+1) = X(k+1) + ...
        x(n+1)*exp(-%i*2*%pi*k*n/N);
    end
end

// Display DFT
disp("Input Signal:");
disp(x);

disp("DFT Coefficients:");
disp(X);

disp("Magnitude Spectrum:");
disp(abs(X));

disp("Phase Spectrum:");
disp(atan(imag(X),real(X)));

// Plot Input Signal
scf(1);
clf();

subplot(3,1,1);
plot2d3(0:N-1,x);
xtitle("Input Signal","n","Amplitude");
xgrid();

// Magnitude Spectrum
subplot(3,1,2);
plot2d3(0:N-1,abs(X));
xtitle("Magnitude Spectrum using Direct DFT","Frequency Index","Magnitude");
xgrid();

// Phase Spectrum
subplot(3,1,3);
plot2d3(0:N-1,atan(imag(X),real(X)));
xtitle("Phase Spectrum using Direct DFT","Frequency Index","Phase");
xgrid();

disp("DFT using Direct Method completed successfully.");

```
# OUTPUT: 

<img width="691" height="572" alt="image" src="https://github.com/user-attachments/assets/4f162e93-667d-4949-b62d-c51ad3480f64" />


# RESULT: 

Thus ,the Discrete Fourier Transform and fast Fourier Transform of the given sequence wad obtained and its magnitude and phase spectrum were plotted
