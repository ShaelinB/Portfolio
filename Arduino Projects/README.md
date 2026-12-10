# ⚡ Arduino Projects

<img src="Images/Logo.png" alt="Arduino Projects" width = 250>

**Created:** November 2025  

**Skills Used:** Arduino, C++, Processing, GitHub, Unity, Teamwork  

**Genre:** Arduino Implementations

**Description:** A collection of interactive projects, including games, automated systems, and alternative controllers.

**Where to view:** [Project 1 - Automatic Watering System](https://github.com/ShaelinB/470/tree/main/Project%201%20-%20Plant%20Problem), [Project 2 - Alternative Controller](https://github.com/ShaelinB/470/tree/main/Project%202%20-%20Alternative%20Controller), [Project 3 - Etch A Sketch](https://github.com/ShaelinB/470/tree/main/Project%203%20-%20Art%20Meets%20Engineering), [Project 4 - Heist Simulator](https://github.com/ShaelinB/470/tree/main/Project%204%20-%20You%20or%20a%20Friend's%20Problem)

---

**Problem and Goal**

The main challenge was learning how to use the Arduino and integrate it with different hardware components and software environments. The goal of these projects was to gain hands-on experience creating a variety of interactive systems, games, and automated machines.

**Ideation**

For the first project, I needed to create something that could help care for a plant. I considered the challenges people face when they are away from home, such as plants not receiving enough water or sunlight. After exploring several possibilities, I decided to create an automatic watering system because it required fewer additional components.

For the second project, I needed to create a game controller using the Arduino. I thought about the physical motions people use while cooking and decided that a cooking game with a custom controller would be engaging. I chose pancake flipping because it could be represented through a physical motion similar to the one used in real cooking.

For the third project, I needed to use the Arduino as part of an art project. I wanted the Arduino to create the art rather than simply be the art itself. After considering several ideas, I chose to create an Etch A Sketch because I already had the necessary components.

For the fourth project, a teammate and I reviewed the components we had available and decided to use an ultrasonic sensor. We initially considered creating a game based on avoiding laser beams like spies, but we wanted a stronger reason for the player to approach the sensor since it can determine distance. This led us to develop a heist-themed game in which players would steal gems without being detected by the camera.

**Design**

For the first project, I researched similar automatic watering systems and created a list of the required components. I then designed a circuit diagram. Because Tinkercad did not include all of the components I needed, I created the diagram separately before purchasing the remaining parts. Fortunately, an Amazon kit included most of the components required for the system.

For the second project, I designed the game around a chef working at a diner and flipping pancakes to earn positive reviews. The player loses after receiving three bad reviews. I researched the available components and selected an accelerometer capable of measuring movement across three axes. I then created a circuit mockup and planned the Unity code structure, including methods for tracking the pancake state, spawning pancakes, calculating scores, updating text, flipping pancakes, and reading data from the Arduino.

For the third project, I chose to create an Etch A Sketch because I wanted the Arduino to actively generate the artwork. I designed the project so that the positions of two potentiometers corresponded to positions on the drawing canvas. I created a circuit mockup in Tinkercad and documented the required materials.

For the fourth project, we initially considered using a servo motor to create a moving camera. However, we decided that a motor-driven sensor would provide a greater range of motion. We also created a Tinkercad version before beginning implementation to verify that the design was feasible.

**Implementation and Iteration**

For the first project, implementation was the primary challenge because I had not previously worked with most of the components. One difficulty was keeping the wires connected, especially because I only had male jumper wires and needed longer wires to reach the plant. I used tape and carefully twisted the wires to keep them in place. I also stripped some of the wires with scissors because I did not have wire strippers. After creating the initial circuit, I tested it and discovered that it did not work. The wires were not making a reliable connection with the relay, and the relay activated with a LOW input instead of a HIGH input. I adjusted the wiring and changed the code so that the system turned on when the moisture level fell below the threshold and turned off when the plant had enough moisture.

For the second project, I created the circuit by connecting the accelerometer to the Arduino and attaching it to a pan. In the Arduino IDE, I read the accelerometer’s x-axis value and the current time. The program checked whether the x-axis value exceeded the flip threshold and whether enough time had passed since the previous flip. If both conditions were met, the program registered a flip and recorded the time. A reset threshold prevented the system from remaining in the flipped state. The Arduino sent the flip state and x-axis value to Unity. Unity reset the game variables at the beginning of each round, read and validated the Arduino data, and checked whether the player had reached three bad reviews. When a flip was detected, the game determined whether it was the first or second flip for the pancake. It then evaluated the pancake’s state, calculated the score, and spawned a new pancake. If the timer reached zero, the pancake was marked as overcooked and the score was calculated automatically. The main challenge was handling invalid data and preventing unintended inputs. I added additional validation and a cooldown system after discovering that players could accidentally trigger repeated flips, which often resulted in undercooked pancakes and unfair losses.

For the third project, I connected two potentiometers and a button to the Arduino. The Arduino read the potentiometer values, mapped them to the Processing canvas, and determined the button’s state. It sent the x-position, y-position, and button state to Processing. Processing validated the incoming data, drew a line between the previous and current positions, and cleared the screen when the button was pressed. The main challenge was learning Processing, which I addressed through documentation and additional research.

For the fourth project, our initial design used a servo motor, but we changed to a DC motor because it provided a greater range of motion. We also discovered that the phototransistors were not detecting light because we had used a 220-ohm resistor instead of a 10-kilohm resistor. In addition, our first implementation did not include an H-bridge, which caused the sensor wire to wrap around the motor as it rotated. After correcting these issues, the game began by rotating the sensor while checking the player’s distance. If the player moved closer than 60 centimeters, they were caught. The player won by removing the gems from the pillars while avoiding detection by the sensor and phototransistors.

**Contributions and Reflection**

These projects taught me how Arduino can support a wide range of experiences, from useful automated systems to interactive games and alternative controllers. The most challenging aspect was designing and troubleshooting the circuits because I had more prior experience with programming than with physical electronics. Working through wiring problems, sensor limitations, and hardware constraints strengthened my ability to debug both physical and digital systems.

---

**Project Materials**

- [Images]([Images])
- [Code Samples]([Code%20Samples])