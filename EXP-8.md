# HAMMING WINDOW BASED FIR FILTER DESIGN
# AIM :
To design a Low Pass FIR filter using Hamming Window and study its frequency characteristics.
# THEORY:

Hamming window is defined as:

w(n)=0.54-0.46cos⁡(2πn/N)

Characteristics:
Reduced side lobes

Better stopband attenuation (~41 dB)

Slightly wider main lobe than rectangular

Reduced ripple

Design Equation:

h(n)=h_d (n)⋅w(n)

Where hd(n) is ideal impulse response.

# ALGORITHM:
1.	Choose N and ωc
2.	Compute ideal impulse response
3.	Generate Hamming window
4.	Multiply and obtain h(n)
5.	Plot magnitude & phase

# MATLAB CODE :
<img width="3072" height="4096" alt="image" src="https://github.com/user-attachments/assets/5a4a501d-aef7-4dd6-af51-650d1d2c5a14" />

<img width="3072" height="4096" alt="image" src="https://github.com/user-attachments/assets/89476add-39ca-4dc1-a4ec-17b6b3f82dd9" />


# OUTPUT GRAPH :
<img width="3072" height="4096" alt="image" src="https://github.com/user-attachments/assets/2e1e7f62-08af-4b34-9328-53f99933403b" />

# RESULT :
The FIR filter was designed using Hamming window .

