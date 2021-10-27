Welcome to the ICT2101-2201-Team-Project wiki!

![test image](https://en.wikipedia.org/wiki/Pusheen#/media/File:Pusheen_the_Cat.png)

INTRODUCTION

The aim of the project is to provide a robotic toy for educational purposes. Primary school students will be interacting with the robotic car to gain better understanding of logical programming. Our project is expected to provide an interactive and visual way for students to see the status and feedback of the robotic car through some web interface and students would also be able to send command to the robotic car through the web interface.

1. Who is our target audiences?
We decided that our target audiences will be kids, specifically kids from age 7-12 (Primary school range). This means that our challenges/activities should not be too hard, but should be double for a primary school level child.

There are similar programs such as bbc:microbits aimed at primary school kids.
https://microbit.org/get-started/first-steps/introduction/

2. Ideas/Ways to let users play with the robotic cars with the Portal

- Auto generated mazes for user to find their way out
- Obstacles for users to avoid
- Connecting dots (like one touch connect dot game/number chain)
- Set timer required to complete challenge
- Go from Point A to Point B
- Imitate traffic flow 
- Instructions popping up on the screen and they have to follow

For now, we have decided to go with the basic idea of going from Point A to Point B. When we have the basic code down, we can choose from the lists of ideas to improve and make our program more fun and challenging for the user.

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
- Left
- Right
- Stop
- Go (Start)
- Spin *
- 45 degree*

*If we have time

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
- Login page*
- Dashboard
- Interface for user to design program (buttons to press the commands)
- Interface for user to control robot LIVE (ooo)
- Database (for user login, command history)*
- Information about commands user can input (a help manual, e.g type /up to move forward)

Security Features such as *
- Superadmin account (Access control)
- Protect from SQL injection?
- Account lockout after several attempts
- Enables 2FA authentication

* if we have time


