# Stepper motor driver

The following project is to create a stepper motor driver from a GAL 22v10, the listing material is in the [ReadMe](../blob/master/README.md) section.
The code was writen in ABEL-HDL language which was used in ispEXPERT System to compile the program in Max loader and finally burn the program to a GAL in ChipMAX. These systems are obsolete so it'd be hard to find any of these components around there.

First I managed to understand the whole obsolete programming language and get into it.

The main focus is to create a sequence that will follow according to the input buttons, for instance, 3 sequences were chosen to control the stepper motor while a third button will be added to control the direction (Forward and Backward).

![](https://cloud.githubusercontent.com/assets/11566917/20612456/ac13c678-b27f-11e6-92fc-91d409446788.png)

Then add this sequence to Finite-state machine and follow the paths in order to write the code.

![Moore State Machine](https://cloud.githubusercontent.com/assets/11566917/20611805/c811543e-b276-11e6-988f-542ffecd61dd.png)

That sequence is limited by the current state and the next states only, not all the possible ways, since there are 3 input bits for each state it'd be a mess if I completed the diagram, however, this is an illustrated way to follow your path.

After following the sequence, I managed to write every possible state (which I described it's a mess) because it's needed in order to write the program. 

The circuit diagram is the following:

![Circuit diagram](https://cloud.githubusercontent.com/assets/11566917/20611802/b621ee00-b276-11e6-9984-774701aaed58.png)

Three inputs are needed to change your sequence, two of them are for the sequences and the third is to change the direction, the **Control circuit** is basically the GAL and the four outputs go to the **Transistor Array**, the GAL by itself cannot handle the power to control the Stepper motor so I included the Array to compensate this issue, the power supply is basically the needed voltage to do so; this Array negates the outputs so a  **NOT gate** is required to invert that, and every negated output goes finally to the **stepper motor**.


***
The program is described as following, an input X0,X1,X2 will be conditioned, if any case of that is accomplished, then the next state will follow **WITH** every output Y0, Y1, Y2 and Y3.

```
state 0 :
	IF !X0&!X1&!X2 THEN 1 WITH
{ Y0=0; Y1=1; Y2=0; Y3=0;} ELSE
	IF !X0&!X1&X2  THEN 2 WITH
{ Y0=1; Y1=1; Y2=0; Y3=0;} ELSE
	IF !X0&X1&!X2  THEN 2 WITH
{ Y0=1; Y1=1; Y2=0; Y3=0;} ELSE
	IF !X0&X1&X2   THEN 1 WITH
{Y0=0; Y1=1; Y2=0; Y3=0;} ELSE
	IF X0&!X1&!X2  THEN 5 WITH
{Y0=0; Y1=0; Y2=0; Y3=1;} ELSE
	IF X0&!X1&X2   THEN 6 WITH
{Y0=1; Y1=0; Y2=0; Y3=1;} ELSE
	IF X0&X1&!X2   THEN 6 WITH
{Y0=1; Y1=0; Y2=0; Y3=1;} ELSE
	IF X0&X1&X2    THEN 5 WITH
{Y0=0; Y1=0; Y2=0; Y3=1;}
```
