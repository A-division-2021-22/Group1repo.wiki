Material Required

1. Acrylic sheet for the support :

• Density p-1.15-1.19 g/cm³

2. Material used to perform piston cycle:.  
• Plastic   
• Number of piston required=4.   
• Density of plastic p= 0.92-0.94 g/cm³

3. Actuator :.  
• DC Motor of 12 V with current of 300 mA. 
 • Number of DC Motor required =1

## Load calculation

### Connecting Rod i.e.,[Material Acrylic sheet]

Density=1.18g/cm^3

Volume=132.504cm^3

Mass=0.157kg

### Connecting rod cap

Volume=80.837017cm^3

Mass=0.096kg

### Crankshaft

Volume=134.721cm^3

Mass=0.15763kg

### Piston

Volume=133.202cm^3

Mass=0.158kg

### Wheel

Volume=21.73194cm^3

Mass=0.0258kg

### Nylon Rod

Volume=73.594cm^3

Mass=0.0826kg

### Piston cap

Volume=28.875cm^3

Mass=0.0376kg

### Total Mass
 => 0.157+0.096+0.15763+0.158+0.0258+0.0826+0.0376

 Total Mass =0.7146kg

LSM=Total mass/1
LSM=0.7146kg


### Torque

Radius of Nylon Rod= 5.05mm

Coefficient of friction=0.4

Friction=LSM*coefficient of friction

        =0.7146*0.4

        =0.2858kg

Torque=Friction*radius

      =0.2858*0.505

      =0.14432kgcm

Here, Factor of safety[FOS]=1.5

=> Torque=0.2858*1.5

         =0.4287kgcm

## Power calculation

|5 Volt|12 Volt|
|------|-------|

|Arduino*1|12v,60 rpm|
|Actuator*1|Motor DC*1|
|200 mA+100mA|300mA*1|
|300mA|
|300*FOS|
|300*1.5|
|450 mA @5v|450 mA @12v|



