Welcome to the ICT2101-2201-Team-Project wiki!

INTRODUCTION

The aim of the project is to provide a robotic toy for educational purposes. Primary school students will be interacting with the robotic car to gain better understanding of logical programming. Our project is expected to provide an interactive and visual way for students to see the status and feedback of the robotic car through some web interface and students would also be able to send command to the robotic car through the web interface.

1. Who is our target audiences?
We decided that our target audiences will be kids, specifically kids from age 7-12 (Primary school range). This means that our challenges/activities should not be too hard, but should be double for a primary school level child.

There are similar programs such as bbc:microbits aimed at primary school kids.
https://microbit.org/get-started/first-steps/introduction/

2. Our Idea to let users play with the robotic cars with the Portal

- Auto generated mazes for player to find their way out using a grid format (12 x 4)
- Squares that are red in color will be not be accessible by the car, while squares in white can
- Player will set up the play arena with the red squares accordingly in IRL
- Player goals will be finding a way to let car travel from Point A to Point B (the end point)

For now, we have decided to go with the basic idea of going from Point A to Point B. When we have the basic code down, we can configure the mazes to be customizable by the user.

<img src="https://github.com/Team01-2/ICT2101-2201-Team-Project/blob/main/wiki_images/2201Maze.jpg" width="500" height="250">


3. A web-based portal in a language of our choosing.
Since the Car has MSP432, we will be coding the Car in C.
However, we will need to explore and see if the web portal is going to be coded in C or not. (as we are unsure of the transmission of information from car to portal and vice visa is going to be in C only)

If possible, we would use
- Javascript/Python/PHP
- HTML/CSS
for the web portal.

4. Users should be able to observe the robotic car actions reflected in the portal. Therefore, Users should be able to provide a list of commands to the robotic car.
 
List of commands we
- Forward
- Backward
- Spin Left
- Spin Right
- Loop for 'x' number of times

5. The portal should include a dashboard that reflects the various data (e.g. sensor and actuator) from the robotic car.

Data shown in Portal Admin Panel (For debug purposes, not for user)
Information Received such as
- Sensor data such as Ultrasonic/infrared sensor 
- Wheel rotations?
- Speed
- Connected/disconnected
- Time taken to complete the challenge/activities
- History of commands

Data shown in Portal Panel (For user)
- Interface to show the activity/challenge screen (drag drop the commands?/type in the command?/buttons to press the commands)
- Time taken to complete the challenge/activities
- History of commands or previous challenges/activities

What does the Portal need?
- Dashboard
- Interface for user to design program (buttons to press the commands)
- Interface for user to control robot LIVE (ooo)
- Information about commands user can input (a help manual, e.g type /up to move forward)

Security Features such as *
- Superadmin account (Access control)
- Protect from SQL injection?
- Account lockout after several attempts
- Enables 2FA authentication

* if we have time


***
Our Project Management

Our current M1 calculations 

<img src="https://github.com/Team01-2/ICT2101-2201-Team-Project/blob/main/wiki_images/Updated_UseCases.png" width="700" height="450">
<img src="https://github.com/Team01-2/ICT2101-2201-Team-Project/blob/main/wiki_images/Updated_UAW.png" width="500" height="250">
<img src="https://github.com/Team01-2/ICT2101-2201-Team-Project/blob/main/wiki_images/Updated_TCF.png" width="500" height="250">
<img src="https://github.com/Team01-2/ICT2101-2201-Team-Project/blob/main/wiki_images/Updated_ECF.png" width="500" height="250">
<img src="https://github.com/Team01-2/ICT2101-2201-Team-Project/blob/main/wiki_images/Updated_TotalCal.png" width="500" height="250">

Updated as per M2 submissions.