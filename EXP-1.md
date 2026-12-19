<img width="3072" height="4096" alt="image" src="https://github.com/user-attachments/assets/6e293156-6bd2-4455-9c7a-de69c2b9f66a" /># GENERATION OF STANDARD DISCRETE-TIME SIGNALS
# AIM:
To generate and plot standard discrete-time signals using MATLAB.
# APPARATUS REQUIRED:
•	Computer / Laptop
•	MATLAB software
# THEORY:
Discrete-time signals are signals defined only at integer values of time (n).
These signals are basic building blocks in Digital Signal Processing (DSP) and are used for system analysis, filtering, and signal modeling.
Standard discrete-time signals include:
	Unit Impulse
	Unit Step
	Ramp
	Exponential
	Sinusoidal
	Damped Sinusoidal
In MATLAB, discrete-time signals are represented using vectors and plotted using the stem() command.
 Standard Discrete-Time Signals
 
🔹 1. Unit Impulse Signal
δ(n)={■(1,&n=0@0,&n≠0)┤

🔹 2. Unit Step Signal
u(n)={■(1,&n≥0@0,&n<0)┤

🔹 3. Ramp Signal
r(n)=n⋅u(n)

🔹 4. Exponential Signal
x(n)=a^n

🔹 5. Sinusoidal Signal
x(n)=sin⁡(ωn)

🔹 6. Damped Sinusoidal Signal
x(n)=a^n sin⁡(ωn)

# ALGORITHM:
1.	Start the program
2.	Define the sample index n
3.	Generate each standard discrete-time signal
4.	Plot the signal using stem()
5.	Label the axes and title
6.	Stop the program

# MATLAB CODE:
<img width="3072" height="4096" alt="image" src="https://github.com/user-attachments/assets/69fd81f1-d721-4789-9e57-5dcc466e8cca" />
<img width="3072" height="4096" alt="image" src="https://github.com/user-attachments/assets/ea4331ee-ae96-4328-beba-f9db23520202" />



# OUTPUT GRAPH:
<img width="3072" height="4096" alt="image" src="https://github.com/user-attachments/assets/6e3b820b-4106-4eea-9c60-e45d870c765a" />


# Result :
Thus, standard discrete-time signals were successfully generated and plotted using MATLAB.



