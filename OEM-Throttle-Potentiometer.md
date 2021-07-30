### High-Level Purpose: 
    The press of a mechanical throttle will map to an analog voltage in the range of 0V-5V. Additionally, 
    the mechanical pedal is a manual override for the go-kart's autonomous mode. 

will override the go-kart's autonomous mode 

<img src="https://github.com/jimenezjose/EV-GrandPrix/blob/main/Physical_Throttle.jpg" width="30%">

### Schematic:
<img src="https://github.com/jimenezjose/EV-GrandPrix/blob/main/OEM_Throttle_Potentiometer.png" width="50%">

    This OEM Throttle Potentiometer consists of two inputs and two outputs. The Pedal Switch Input voltage expects Vdd=+48V and the 5V 
    Potentiometer Input expects +5V. The Potentiometer Output runs in an analog voltage range of (0V, +5V). The Pedal Switch NO is a digital 
    output pin that reports logical HIGH for a pressed state of the throttle and LOW otherwise. 

### Extra: 
    OEM Throttle Potentiometer consists of 2 independent circuits, a potentiometer, and a switch. 

##### Internal Potentiometer Circuit:
<img src="https://github.com/jimenezjose/EV-GrandPrix/blob/main/Inner_Throttle_Potentiometer_Circuit.png" width="50%">

    The physical press force of the pedal is mapped to a volatage (0,5V) which is then mapped to a motor volatge (0, 48V). 
    The Potentiometer Output pin is the output of a voltage divider using resistor values 220Ω and the internal variable resistor value.

##### Internal Microswitch Circuit:
<img src="https://github.com/jimenezjose/EV-GrandPrix/blob/main/Inner_Throttle_Microswitch_Circuit.png" width="50%">

    The manual override of the throttle is implemented using the internal microswicth logic. The Pedal Switch NO pin
    is active high once the mechanical pedal is pressed on.