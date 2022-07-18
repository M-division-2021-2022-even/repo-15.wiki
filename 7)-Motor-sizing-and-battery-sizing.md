## Motor Sizing Calculation:
### Required formulae:
F=M*mu
 
where  F : force

  M : mass

  Mu = Coefficient of friction(rubber with rubber)

  T = F * D * Factor of safety

  where T : torque

  D : perpendicular distance


***

### Required information:


RATED RPM AT 12 V | RATED TORQUE IN Kg - Cm AT 12 V
-- | --
1000 | 0.12
500 | 0.25
300 | 0.35
200 | 0.5
150 | 0.8
100 | 1.2
60 | 2
30 | 4
15 | 8
10 | 12
3.5 | 30





MATERIAL 1 | MATERIAL 2 | COEFFECIENT OF FRICTION
-- | -- | --
Aluminum | Aluminum | 1.05
Aluminum | Steel | 0.45
Glass | Glass | 0.9
Glass | Metal | 0.6
Leather | Metal | 0.4
Leather | Wood | 0.4
Nylon | Nylon | 0.25
Acrylic | Acrylic | 0.6
Rubber | Rubber | 1.16
Rubber | Wood | 0.5
Skin | Metals | 0.9
Wood | Wood | 0.3
Wood | Metal | 0.4



 ### Calculation:
  * Motor Selection for crusher:
      
     Mass of one wheel=70g 
                                               
 Mass of four wheels=280g=0.28kg
         
      Mass of 1 rod=170 g
            mass of 2 rod=340 g
          total mass,M=0.28+0.34
                     =0.62 kg

Mu=1
   F=M*mu

=1 * 0.62

=0.62 kg

   T = F * D * Factor of safety
=0.62* 3.35 * 1.5

=2.077 * 1.5

=3.12 kgcm
 
We need a DC motor providing us with torque of 3.12 kg-cm which is nearly equal to 4 kg-cm. We can choose DC motor of 30 rpm.
Since we have two crushers, we need 2 DC motor of 30 rpm each.

Operating Voltage = 12v

Hence we will be using an adapter of 12v.

***
 * Motor Selection for conveyer belt:
       
 
                                               
 Mass of  belt=350 g
mass of roller=80 g
mass of nylon rod=160 g
total mass,M=350+80+160=590 g=0.59 kg

Mu=0.56
   F=M*mu

=0.56 * 0.59

=0.342 kg

   T = F * D * Factor of safety
=0.342* 3.25 * 1.5

=1.67kgcm
 
We need a DC motor providing us with a torque of 1.67 kg-cm which is nearly equal to 2 kg-cm. We can choose DC motor of 60 rpm.

Operating Voltage = 12v

Hence we will be using an adapter of 12v.

## Adapter Sizing Calculation:

The dc motor requires about 300 mA of current and 12V of volatge.

Total current for DC motors :
                            = (300)(3)
                            = 900 mA

IR sensor requires 20mA of current and works at 5V.

Total current for IR sensor = (20)(2)= 40mA

LED Display requires 5mA of current.

Total current for LED display = (5)(1)


LCD Display requires 5mA of current.

Total current for LCD display = (5)(1)

Arduino keypad requires 1mA of current.

Buzzer requires 20mA of current.

Total current for Arduino keypad= (1)(1)

I1=900mA

I2=71mA



 Current required = I1 * (factor of safety)

                   = (900)(1.2)

                   =1080mA

                   =1.08A

current required = I2 * factory of safety
                  =71*1.2

                  =85.20mA

Total current = 1.08+0.0825

              =1.1625mA

We require one adaptor of 12V and 1.5A specifications and another adapter of 5V 1A specifications.


