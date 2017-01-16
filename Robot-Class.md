[<< Back](https://github.com/SummitRobotics/FRC2017/wiki/Code-Reference)
# Robot Class

From Package: org.first.frc.team5468.robot

## Public Variables

- hardwareMap
 + Type: RobotMap
 + Instance of the class that manages the robot's hardware
- programManager
 + Type: ProgramManager
 + Instance of the class that manages all of the autonomous and teleop programs that the robot can run

## Class Variables

- autoChooser
 + Type: SendableChooser<String>
 + Holds the program chooser for the autonomous program
- teleopChooser
 + Type: SendableChooser<String>
 + Holds the program chooser for the teleop program
- auto
 + Type: AutonomousProgram
 + Holds the instance of the autonomous program that the robot will be running (set during autonomousInit())
- teleop
 + Type: TeleopProgram
 + Holds the instance of the teleop program that the robot will be running (set during teleopInit())

## Global Methods