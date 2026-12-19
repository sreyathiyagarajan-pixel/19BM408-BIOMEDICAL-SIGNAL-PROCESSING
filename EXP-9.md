# HANNING WINDOW BASED FIR FILTER DESIGN

# AIM:

To design a Low Pass FIR filter using Hanning (Hann) Window and analyze its response.
# THEORY :

Hanning window is defined as:

w(n)=0.5-0.5cos⁡(2πn/N)

Characteristics:

1)Smooth tapering at ends

2)Reduced spectral leakage

3)Moderate stopband attenuation (~31 dB)

4)Wider main lobe than Hamming

Design Equation:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Select N and ωc
2.	Compute ideal response
3.	Generate Hanning window
4.	Multiply and obtain FIR coefficients
5.	Plot response

# MATLAB CODE :
<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/8ca242d4-dba0-41ac-91ec-096467a46478" />
<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/2955cccd-e184-49b2-b6ef-2aea3ad50868" />


# OUTPUT GRAPH :
<img width="720" height="1280" alt="WhatsApp Image 2026-12-19 at 8 05 44 PM" src="https://github.com/user-attachments/assets/9595169d-cc46-4988-b307-f4a269352799" />


# RESULT :
The FIR filter was designed using Hanning window.
