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

Density of Acrylic=1.18g/cm^3
Density of Plywood=0.55g/cm^3
Density of PVC=1.38g/cm^3
Density of Nylon=1.16g/cm^3

### Side plates i.e.,[Material Acrylic sheet]

Volume=871.5cm^3

Mass=1.02kg

### Acrylic base

Volume=270cm^3

Mass=0.31kg

### Crankshaft

Volume=245.6cm^3

Mass=0.287kg

### Piston

Volume=508.92cm^3

Mass=0.6kg

### Small Pulley

Volume=98.9601cm^3

Mass=0.116kg

### Large Pulley

Volume=292.691

Mass=0.34kg

### Upper scale

Volume=64cm^3

Mass=0.07552kg

### Nylon long rod

Volume=61.5cm^3

Mass=0.071kg

### Model Base (Material Plywood)

Volume=1007cm^3

Mass=0.55kg

### Motor base

Volume=270cm^3

Mass=0.14kg

### Cylinder (Material PVC)

Volume=1320.64cm^3

Mass=1.8kg

### Total Mass
 => 0.31+1.02+0.55+0.14+0.071+0.116+0.34+0.0755+0.6+1.8+0.27

 Total Mass =5.29kg

LSM=Total mass/1
LSM=5.29kg


### Torque

Radius from centre=7.5*4=30cm

Coefficient of friction=0.4

Friction=LSM*coefficient of friction

        =5.29*0.4

        =2.116kg

Torque=Friction*radius

      =2.116*30

      =63.48kgcm

Here, Factor of safety[FOS]=1.5

=> Torque=*1.5

         =0.4287kgcm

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



