Welcome to the Ultrasonic-Sensor-test wiki!

Ultrasonic ranging module HC - SR04 provides 2cm - 
400cm non-contact measurement function, the ranging accuracy can reac
h to 3mm. The modules includes ultrasonic transmitters, receiver and cont
rol circuit. The basic principle of work: 
(1) Using IO trigger for at least 10us high level signal, 
(2) The Module automatically sends eight 40 kHz and
 detect whether there is a pulse signal back. 
(3) IF the signal back, through high level , time o
f high output IO duration is the time from sending ultrasonic to returning. 
Test distance = (high level time×velocity of sound 
(340M/S) / 2

Wire connecting direct as following:

1) 5V Supply 
2) Trigger Pulse Input 
3) Echo Pulse Output 
4) 0V Ground 