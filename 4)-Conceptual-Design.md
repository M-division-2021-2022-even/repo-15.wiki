## ESTABLISHING FUNCTIONS :-

|S. No.|Functions from user perspective|functions from designer perspective|
|-------|-------------------------------|-----------------------------------|		
|1|	Indicator after completion|	LED indicator|
|2|	Continuous power supply|	Battery powered or plug in|
|3|	Crushing of the paper cup|	To reduce the size of the cup|
|4|	Machine should be safe to use|	Crusher will be covered|
|5	|Store the crushed cup	|A storage bin for crushed cups|
|6|	Machine should crush the cups itself|	It will be semi-automated in design|
|7|	Indicate when the storage bin is full|	LED indicator| 
|8|	Display the number of cups crushed|	LCD indicator|
|9|	Crush the cups to a small size	|Crusher will be installed|
|10|	Can work for both commercial and domestic|	Crusher can be used for commercial use|


## FUNCTION TREE :-
![image](https://user-images.githubusercontent.com/105299035/168794770-95cb6d89-9390-434e-b8f6-d04a5eeb89b4.png)


## MORPHOLOGICAL CHART :-
					
|Serial No.|	Subfunction|	Means 1|Means 2|	Means 3|	Means 4|
|----------|---------------|-----------|-------|---------------|---------------|
|1|	INDICATIONS|	LED indicator ![LED3_2MA](https://user-images.githubusercontent.com/105123774/168845857-76bc8e4c-6e0a-4e6c-81dc-65d5dda53014.png)|	Buzzer ![piezo-buzzer-500x500](https://user-images.githubusercontent.com/105123774/168846322-2c99f6f3-0367-4798-8152-cfcf89952b5f.jpg)|	LCD Display ![51jy8enJluL _SX425_](https://user-images.githubusercontent.com/105123774/168846960-730606a3-e956-498a-b427-c77042d1f93b.jpg) |	Vibration|
|2|	CRUSHING PROCESS|	Manual crusher ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTifkvLbHr2i3tTGzj19mxkzwWk8lwWJ9EAXw&usqp=CAU)|	Gear-driven crusher ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcR6O4YuSB_kOuNHXghZD-XPru64UzHMIFobwg&usqp=CAU)|	Piston operated machine ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQafrSN-WtFZmHcYvKPbKJ04EDli1tY9GlpEQ&usqp=CAU)	|Roller crusher ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRBLPt9_x60pEvshY3TumMlq68MUTALSjBKhw&usqp=CAU)|
|3|	COLLECTION OF CUPS|	Clutches|	Gripper belt|	Robot arm|	Conveyor belt|
|4|	DISPOSING|	Bin|	Boxes|	tray|	Plastic/Jute bags|
|5|	Outer body of the machine|	Cardboard|	PVC board|	Fibre-glass|	Plywood|
|6|	Indicate when the bin is full|	Beep|	Buzz|	LED indicator![LED INDICATOR 2](https://user-images.githubusercontent.com/105209163/168849457-a7e1db2f-d961-45f3-9b49-4b3c5013a4b3.jpg)|	Generate a tone|
|7|	Display number of cups crushed|	LCD	|OLED|	AMOLED|	POLED|
|8|	SENSORS	|Infrared sensors|	Ultrasonic sensors|	Proximity sensors|	Optical sensors|
|9|	STARTING OF MACHINE|	Switch	|Touchscreen|	App|	Remote|

## GENERATED CONCEPTS  

***

**Concept 1 (BY : SPARSH)**

A)

![image](https://user-images.githubusercontent.com/105299035/168795893-f1a4cd2e-4b2e-4eb0-b75d-8e72bdaf996b.png)


The machine is started through a switch and as the cup is put on the machine it moves towards the process section through conveyor belt and get sensed through the IR sensor and moves towards the roller crusher part where it gets crushed and dropped directly to our storage bin.					
		
B)

![image](https://user-images.githubusercontent.com/105299035/168800756-e290f72b-371a-4275-8cfe-85ba31845df9.png)


When the cup are dropped in the machine through a robot arm, the machine detects the input of the cups and indicates the entry of the cup through buzzer Thereafter it is taken to the section where blades are present . The blades are linked to a motor as the motor rotates the blades also start rotating and the cups are crushed and stored in a box.


C)

![image](https://user-images.githubusercontent.com/105299035/168801309-bd45e2cd-d7d4-4cbb-bee5-90ad8d53c5d6.png)




This is a semi-automated crushing machine that is user-controlled and works on the input signal obtained by the machine. It is very useful in crushing the large number of cups in very less time.

The cups are carried into a machine through a conveyor belt for safety purposes which contains sharp blades to destroy them, then it is passed to a storage bean with the help of a conveyor belt.
We can make some changes like adding sensors that notice the storage and also can add other sensors which can count the total numbers of cups and displays it on the LCD screen, that is entering into the machine, along with this it can have a LED Indicator for storage capacity. 

**Concept 2 (BY : NISARGA)**

A) JAW CRUSHER

![Schematic-illustration-of-a-jaw-crusher-by-J-Quist](https://user-images.githubusercontent.com/105123774/168831671-852580ba-2d64-4dc3-8263-0741385f7e97.png)

The jaw crusher is a workhorse and can commonly be seen as a mobile crushing unit. A principal illustration of the crusher is shown in the figure.There are two plates, one fixed and one moving. The moving one is driven by an eccentricity on the shaft, on which the flywheel sits. The rock material is fed in between the two plates and is compressed repeated times as it falls further down into the chamber. The size control is implemented by setting the gap between the two plates at the bottom of the crusher.

![220px-Scheme_Jaw_Crusher](https://user-images.githubusercontent.com/105123774/168831132-34683bb8-eb62-4455-99d4-2ff9a8e57484.gif)


B)HPGR (High Pressure Grinding Roller) crusher


 ![crusher](https://user-images.githubusercontent.com/105123774/168833794-c04de303-3c8a-453a-b512-7bd66ee0b02b.png)


A schematic illustration of an HPGR is shown in the figure. The HPGR machine is a roller crusher equipped with hydraulic cylinders pushing on the floating roller (left side in Figure) towards the fixed side, creating a compressed bed of rock. Both rollers are rotating with the same speed but in opposite directions. The paper cups are fed in between the two rollers and compressed. The high stress causes the cups to get compressed in no time, then pushed down and are directly stored in the disposal bins.The roller speed and the pressure being applied can be controlled using Arduino.

C) Photovoltaic powered crushers:

![image](https://user-images.githubusercontent.com/105123774/168840736-52e87420-4573-4548-8f9f-13a942bce10e.png)


A motor is connected to a nut-bolt which is further connected to two rods. The rods are having gears on them as the motor starts rotating, bolt moves forward and the rods which are further connected to the metal plate also start moving and hence the cups are crushed. The whole machine is driven by the photoelectric effect. The cups after being crushed are collected in the storage bin. The sensor in the storage bin gives an indication when full.
