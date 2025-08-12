# Tractive System Active Light
We require TSAL to indicate the status of the TS. It must not perform any other function.\

### Green TSAL
The green TSAL must remain continuously on iff the LVS is active, all the AIRs (C+ and C-) are closed, 
the pre-charge relay is closed and the voltage on the vehicle side of the AIRs inside the TSAC does not exceed 60V DC. 
Part to the left of C+ and C- is called the accumulator side and one to the right of it is called the vehicle side. 
We have Sherlock connectors between AIRs and the MC. 

## Red TSAL 
The red TSAL must flash continuously iff the LVS is active and the voltage across the MCs does not exceed 
60V DC. 

The two lights must detect their respective signals independently using independent circuits. The state of one
of the lights should not be inferred by referring to the state of the other. 

No use of software inside the TSAL circuitry. There must be a green indicator inside the cockpit that goes on when the gree TSAL is on.

Signals checked by the TSAL are SCS. The safe state of both the lights is off. Red light must not be illuminated
for visible check upon LV power re-cycling. 

Red light does not need to check for an open circuit, because it has to remain off even if there is. 

Green light need not check if there is an open circuit when the desired state of the relays is opened, because if the desired state is open and
the mechanical state is closed, the red TSAL would light up because of charging, contradicting the desired state. 
