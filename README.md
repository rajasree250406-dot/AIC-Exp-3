# 3.Design-implement-of-Schmitt-trigger-circuit-using-Op-amp
**Aim:**
To design and implement Schmitt-trigger-circuit-using-Op-amp

**APPARATUS REQUIRED:**
S.No	Name of the Apparatus	Range	Quantity
1.	Function Generator	3 MHz	1
2.	DSO	30 MHz	1
3.	Dual RPS	(0 – 30) V	2
4.	Op-Amp	µA741	1
5.	Bread Board		1
6.	Resistors	1K,27K,39K,33K	1
7.	Connecting wires and probes	As required	

**THEORY:**

The circuit shows an inverting comparator with positive feedback. This circuit converts irregular shaped wave forms to a square wave or pulse. The circuit is known as the Schmitt trigger (or) squaring circuit. The input voltage Vin changes the state of the output Vo every time it exceeds certain voltage levels called the upper threshold voltage VUT and lower threshold voltage VLT.
When Vo= - Vsat, the voltage across R1 is referred to as lower threshold voltage, VLT. When Vo=+Vsat, the voltage across R1 is referred to as upper threshold voltage VUT. The comparator with positive feedback is said to exhibit hysteresis, a dead band condition.
 

**DESIGN:**
1.	Select the desire value of Vut & Vlt with same magnitude & opposite polarity. Let VUT = 0.3V & VLT = -0.3V.
2.	For Op-amp 741C ± Vsat ≡ ±12V. And assume Vref = 0, Since the another end of R1 is grounded.
3.	If Vo = +Vsat the voltage at the positive terminal will be (voltage from potential divider R1 & R2).
VUTP = [R1/(R1+R2 )](+Vsat)
VLTP = [R1/(R1+R2 )](-Vsat) 0.3=[R1/(R1+R2 )](+12)
0.3/12=[R1/(R1+R2 )]
0.025(R1+R2)=R1
0.025R2=(1-0.025)R1 R2=(0.975/0.025)R1 R2 = 39 R1
Assume R1=1KΩ
R2=39 KΩ

 
**PROCEDURE:**
1.	Design the value of circuit components and select VUT & VLT as given in the design procedure.
2.	Connect the circuit as shown in the circuit diagram.
3.	Apply the input signal to the input terminal of op-amp & set VUT & VLT values.
4.	Note down the readings from the output waveform.
5.	Plot the graph & show the relationship between Input sine wave & Output


  **CIRCUIT DIAGRAM**
<img width="1600" height="1132" alt="WhatsApp Image 2026-11-29 at 3 03 44 PM" src="https://github.com/user-attachments/assets/694f5847-3e73-4a89-a1a3-7f0ba33638f7" />




  **MODEL GRAPH:**
<img width="1600" height="1381" alt="WhatsApp Image 2026-11-29 at 3 03 44 PM (1)" src="https://github.com/user-attachments/assets/30faf26f-f916-4290-9e17-9ed6df271de7" />


  **TABULATION:**
  <img width="1600" height="1077" alt="WhatsApp Image 2026-11-29 at 3 03 45 PM" src="https://github.com/user-attachments/assets/c5634442-c392-404d-b870-81adeb96494e" />

 

**CIRCUIT DIAGRAM AND WAVEFORM IN LTSPICE:**

<img width="720" height="946" alt="WhatsApp Image 2026-11-04 at 8 19 33 AM (2)" src="https://github.com/user-attachments/assets/86eee01e-4229-4537-b09e-3a2d1fb8c386" />


<img width="720" height="1304" alt="WhatsApp Image 2026-11-04 at 8 19 34 AM (3)" src="https://github.com/user-attachments/assets/4c3bc2f6-a27c-4865-842f-e64bff7ed8da" />




**RESULT:**
Thus a Schmitt trigger is designed and tested using op-amp IC 741.
