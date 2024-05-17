# Final Project - Vibration Sensor Integration to Pinball Project
## Introduction
For my individual project for the pinball project, I propose to create obstacles in the course, primarily bumpers, hooked up with vibration sensors to score points for the game. This scoring mechanism will interface with the central Arduino to display the score calculated with the vibration sensor and a set amount of points per hit.
### Components
The main components of this individual project are vibration sensors and bumpers, with the possibility to tie in other 3D printed components. The vibration sensor can act as an indicator of an object being struck in the playfield, which can correlate to points scored. The goal is to balance the amount of vibration to the amount of points for the user.
### Foreseen Challenges
The main challenge of this individual project is creating the interface between the solenoids for the bumpers and how to read their vibrations into the vibration sensor, and correlating the vibration sensor signal into a score for the game.

## Process

### Building the bumper
The bumper was a difficult design to figure out. A lot of pinball machine bumpers have a very complex triggering and reset system, with many small parts such as a skirt to detect the ball, springs and pieces to reset the bumper after the solenoid or plunger fires.

(this photo is not my own. All credit to https://myplace.frontier.com/~woodrails/physics/popbumpers.html)

**Figure 1: Schematic of a Bumper**

![](https://github.com/eicherbe/ECE484Pinball_VibrationSensor/blob/main/Photos%20of%20bumper/popbumper.gif)

The solution to creating a simpler mechanism was to create a simple circuit in order to fire the solenoid. To do this, I created a 3D file to print that has a hollow hole in the bumper to feed wire through. From there, the wire was secured to the head of the bumper using copper tape to conduct the electricity through. I drilled a hole into the playfield itself to create the second half of the circuit by adding wire and copper tape to it. Lastly, I hooked up the wires to the 5 volt pin in an arduino, with that feeding to a relay in order to supply the solenoid with the 12 volts that is required to fire. The circuit completes when the metal ball used for play connects the two pieces of tape together, which fires the solenoid and launches the ball.

**Figure 2: Cross Section of the Bumper**

![](https://github.com/eicherbe/ECE484Pinball_VibrationSensor/blob/main/Photos%20of%20bumper/bumper%20print.png)
