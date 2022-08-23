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

Volume=162.504cm^3

Mass=0.25kg

### Connecting rod cap

Volume=101.837017cm^3

Mass=0.15kg

### Crankshaft

Volume=159.721cm^3

Mass=0.39kg

### Piston

Volume=173.202cm^3

Mass=0.518kg

### Wheel

Volume=21.73194cm^3

Mass=0.18kg

### Nylon Rod

Volume=93.594cm^3

Mass=0.47kg

### Piston cap

Volume=48.875cm^3

Mass=0.53kg

### Total Mass
 => 0.25+0.15+0.39+0.51+0.18+0.47+0.53

 Total Mass =2.48kg

LSM=Total mass/1
LSM=2.48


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



