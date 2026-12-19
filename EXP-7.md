# RECTANGULAR WINDOW BASED FIR FILTER DESIGN
# AIM :
To design a Low Pass FIR filter using Rectangular Window and analyze its magnitude and phase response using MATLAB.
# Theory :
Rectangular Window
The Rectangular window is defined as:
        w(n)=1≤n≤N
Characteristics:
Narrowest main lobe

Highest side lobes

High ripple (Gibbs phenomenon)

Sharp transition width

It simply truncates the ideal impulse response.

Design Equations
Ideal Low Pass Impulse Response:

h_d (n)=(sin⁡ω_c (n-α))/(π(n-α))

Where:

α=N/2

Actual filter:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Choose filter order N
2.	Choose cutoff frequency ωc
3.	Generate ideal impulse response
4.	Generate rectangular window
5.	Multiply both
6.	Plot frequency response

# MATLAB CODE :
<img width="3072" height="4096" alt="image" src="https://github.com/user-attachments/assets/c44dc686-0890-4b38-8cd5-0153e43b45ae" />
<img width="3072" height="4096" alt="image" src="https://github.com/user-attachments/assets/15e4f017-e1e2-4cf1-8c4f-d2d594899e77" />


# OUTPUT GRAPH :
<img width="3072" height="4096" alt="image" src="https://github.com/user-attachments/assets/11c03fb0-30dc-48a7-8165-c8dd829239e6" />

# RESULT :
The FIR filter was designed using Rectangular window.
