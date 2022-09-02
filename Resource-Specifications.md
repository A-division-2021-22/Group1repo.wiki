Material Required

1. Acrylic sheet for the support :

• Density p-1.15-1.19 g/cm³

2. Material used to perform piston cycle:.  
• Acrylic and PVC.  
• Number of piston required=4.   
• Density of plastic p= 0.92-0.94 g/cm³

3. Actuator :.  
• DC Motor of 12 V with current of 300 mA. 
 • Number of DC Motor required =1

## Load calculation

Density of Acrylic=1.18g/cm^3

Density of PVC=1.38g/cm^3

### Crankshaft

Volume=240.6cm^3

Mass=0.2kg

### Piston

Volume=501.92cm^3

Mass=0.49kg

### Small Pulley

Volume=91.9601cm^3

Mass=0.09kg

### Large Pulley

Volume=283.691cm^3

Mass=0.31kg

### Cylinder (Material PVC)

Volume=1156.64cm^3

Mass=0.83kg

### Total Mass
 => 0.2+0.49+0.09+0.3+0.83

 Total Mass =1.92kg

LSM=Total mass/1
LSM=1.92kg


### Torque

Radius from center=3.3cm

Coefficient of friction=0.4

Friction=LSM*coefficient of friction

        =1.92*0.4

        =0.74kg

Torque=Friction*radius

      =0.74*3.3

      =2.43kgcm

Here, Factor of safety[FOS]=1.5

=> Torque=Torque*1.5

         =3.64kgcm

therefore, We require 1 dc motor of 60rpm.

## Power calculation

|5 Volt|12 Volt|
|------|-------|
|Arduino*1|12v,60 rpm|
|Actuator*1|Motor DC*1|
|200 mA+100mA|300mA*1|
|300mA|300mA|
|300*FOS|300*FOS|
|300*1.5|300*1.5|
|450 mA @5v|450 mA @12v|



