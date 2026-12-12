# Stability-Analysis-using-Bode-Plot
## Aim:
To analyse the stability of the system having open loop transfer function, G(S)=1/(S(1+0.5S)(1+0.1S)) using bode plot and verify it using MATLAB. 
## Apparatus Required:
Computer with MATLAB software

## Theory:
<img width="1786" height="3049" alt="image" src="https://github.com/user-attachments/assets/0f13161e-b061-4b5f-bcaa-a8dd90107ded" />

<img width="1600" height="1137" alt="image" src="https://github.com/user-attachments/assets/0147029c-b640-4729-8196-ee03c37a2a07" />

<img width="2112" height="2841" alt="image" src="https://github.com/user-attachments/assets/e3e94b04-576a-4988-bd45-9374b390dd94" />

## Procedure:
	Open MATLAB software
	Open a new script file.
	Type the program.
	Save and Execute the program.
	Determine the gain crossover frequency, phase cross over frequency, gain margin and phase margin.
	Also determine the stability.

## Program: 
```
num=[1];
den=[0.05 0.6 1 0];
sys=tf(num,den)
bode(sys)
grid on;
[gm pm wpc wgc]=margin(sys)
gmindb=20*log10(gm)
if(gmindb > 0 && pm > 0)
    disp('stable')
elseif(gmindb == 0 && pm == 0)
    disp('marginally stable')
else
    disp('unstable')
end
```
## Output:
<img width="657" height="510" alt="image" src="https://github.com/user-attachments/assets/879f5724-e4a5-4f25-803e-38a647bbb225" />
<img width="657" height="510" alt="image" src="https://github.com/user-attachments/assets/6797263c-9adf-442d-8073-6fd345aaf123" />

## Result:
Thus the bode plot for the given transfer function was drawn and verified using MATLAB.
Gain margin = 12.0000
Phase Margin = 60.4231
Gain crossover frequency = 4.4721
Phase crossover frequency = 0.9070
gmindb = 21.5836
The system is  stable
