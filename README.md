Slide 1: Infrared Based Water Turbidity Monitoring System using Arduino Uno
Naren N 
Slide 2: Introduction
Turbidity is the cloudiness of water caused by suspended soil, silt and organic matter. Lab meters are accurate but costly.
Objectives:
Sense changes in water clarity with infrared light
Process the signal on an Arduino Uno
Give a visual alert for turbid water
Relate a threshold to particle concentration
[Image: Prototype with bottle soil filter]
Slide 3: Why Infrared?
[Diagram: Gamma, X-ray, UV, Visible, Infrared, Microwave, Radio, in order of increasing wavelength]
Invisible radiation, about 700 nm to 1 mm
IR LEDs and photodiodes are cheap and easy to interface
Near-IR is less affected by dissolved colour than visible light
ISO 7027 specifies an 860 nm source; hobby LEDs emit about 850–940 nm
Slide 4: Working Principle
Clear water: IR LED → clear sample → photodiode (high signal)
Turbid water: IR LED → particles → photodiode (low signal)
Particles scatter and absorb IR, so less reaches the receiver. The reverse-biased photodiode current I through load R gives V = I × R: more light, higher voltage.
Slide 5: System Block Diagram
Blocks: IR emitter (pin 6), water sample, IR photodiode, Arduino Uno (A0 → 10-bit ADC), Serial Monitor (9600 baud), red LED (pin 9)
ATmega328P, 16 MHz, 5 V • ADC: 0–5 V becomes 0–1023 (about 4.9 mV per step)
Slide 6: Components and Connections
IR emitter S: pin 6 via 220 Ω
IR emitter −: GND
Photodiode short leg: 5 V
Photodiode long leg: A0
Load (20 kΩ + 6 × 220 Ω = 21.32 kΩ): A0 to GND
Red LED (+): pin 9 via 220 Ω
Red LED (−): GND
Also used: Arduino Uno, breadboard, jumper wires, USB cable, plastic bottle and soil
[Image: Breadboard circuit with Arduino Uno]
Slide 7: Program Flow
Setup: pin modes, emitter ON, serial start
Blink LED 3 times (self-test)
Average 20 readings from A0
Signal < 50? Yes: LED ON, print "WEAK". No: LED OFF, print "OK"
The loop then waits 200 ms and repeats from the averaging step. Averaging reduces noise.
Slide 8: Calibration and Testing
Mix dried, sieved soil into clean water (100 mg/L ≈ 100 ppm)
Test 0, 100, 250, 500, 1000, 2000 ppm with fixed sensors and lighting; stir first
Set threshold to the reading at the highest acceptable ppm
NTU (optical) has no single conversion to ppm
Tests and expected results:
Power on: LED blinks 3 times
Clear water: higher reading, LED off
Muddy water: lower reading; LED on if below threshold
IR path blocked: near zero, LED on
IS 10500:2012 drinking limit: 1 NTU (5 NTU permissible). This model cannot resolve such levels and does not test water safety.
Slide 9: Application: Conveyor Belts
[Diagram: IR Tx/Rx, boxes on a conveyor belt, Arduino as counter, sorter or motor control]
Through-beam: object breaks the beam, signal drops
Reflective (shown): object reflects IR, signal rises
Uses: counting, sorting, jam alarms in packaging and baggage handling
Slide 10: Limitations, Future Scope and Conclusion
Limitations:
Relative reading unless calibrated with a standard meter
Affected by ambient light, scratches, bubbles, alignment
Cannot detect germs or dissolved salts
Future scope:
LCD to display the value
Second photodiode at 90° for low turbidity
Wi-Fi monitoring or diverter valve
Conclusion: A low-cost, non-contact clarity indicator and learning tool, built with simple IR sensing and an Arduino.
