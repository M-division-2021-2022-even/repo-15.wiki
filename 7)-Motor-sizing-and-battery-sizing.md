## Motor Sizing Calculatin:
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
                                               
 Mass of four wheels, M=280g=0.28kg

Mu=1
   F=M*mu

=1 * 0.28

=0.28 kg

   T = F * D * Factor of safety
=0.28* 3.35 * 1.5

=0.938 * 1.5

=1.4 kgcm
 
We need a DC motor providing us with torque of 1.4 kg-cm which is nearly equal to 2 kg-cm. We can choose DC motor of 60 rpm.
Since we have two crushers, we need 2 DC motor of 60 rpm each.

Operating Voltage = 12v

Hence we will be using an adapter of 12v.

***
 * Motor Selection for conveyer belt:
       
     Mass of one meter belt=180 g 
                                               
 Mass of 80 cm belt, M=144g=0.144kg

Mu=0.56
   F=M*mu

=0.56 * 0.144

=0.08 kg

   T = F * D * Factor of safety
=0.08* 3.25 * 1.5

=0.39 kgcm
 
We need a DC motor providing us with torque of 0.39 kg-cm which is nearly equal to 0.5 kg-cm. We can choose DC motor of 200 rpm.

Operating Voltage = 12v

Hence we will be using an adapter of 12v.

For Arduino, obstacle IR sensor and LED:5v,2A Adapter is required.