# Voice-Recognition-with-ML
Adding Machine Learning to Your Existing Arduino Project
In this lab, you will build on your earlier Arduino assessment project by adding voice recognition using the Arduino Nano 33 BLE Sense.

Last week, you used the BLE 33 microphone and sensor data to detect sound levels and patterns without AI. In this lab, you will take the next step by using a speech recognition tutorial to recognize spoken commands and connect those commands to actions in the project you already built earlier in the course.

Rather than creating a completely separate system, your goal is to enhance any of the past existing Arduino projects by adding a simple machine learning feature: spoken commands.

This lab introduces the idea that AI and machine learning can be used to make an embedded system more interactive, responsive, and user-friendly.

Learning Objectives
By completing this lab, you will:

use the Arduino Nano 33 BLE Sense microphone for speech recognition

explore a simple machine learning application on embedded hardware

connect spoken commands to behaviors in an existing Arduino project

practice modifying and extending an older project rather than starting from scratch

organize your code clearly using C++ and object-oriented design

compare rule-based input with machine learning-based input

Background
Earlier in the semester, you created an Arduino-based assessment project. That project already performs some useful behavior, such as controlling lights, sounds, sensors, a display, or another interactive feature.

In this lab, you will add voice control to that project.

Instead of pressing a button or relying only on sensor thresholds, the user will be able to speak commands such as:

start

stop

left

right

play

reset

on

off

The exact commands should match the kind of project you built earlier.

For example:

if your project used LEDs, voice commands could turn patterns on and off

if your project played tones or music, voice commands could start or stop playback

if your project had modes, voice commands could switch between modes

if your project was a game, voice commands could trigger actions or reset the game

Lab Scenario
You are improving your earlier Arduino assessment project by adding a voice-controlled interface.

Your program must:

listen for spoken commands using the Nano 33 BLE Sense microphone

recognize at least three commands

connect those commands to actions in your existing project

print recognized commands and actions to the Serial Monitor

Required Idea for This Lab
You must use the project you already made for your earlier Arduino assessment.

You are not building an entirely new system.

Instead, you are adding a machine learning input layer to your old project.

Examples
Depending on the earlier project, your voice commands might:

turn features on or off

start or stop a sequence

play or stop music

change brightness or speed

change the active mode

trigger a special action

reset the system

Required Program Structure
Your project must include:

your main Arduino file

at least three .h files

at least three .cpp files

the speech recognition code integrated with your earlier project

clearly organized code

Suggested Files
YourProjectName.ino

VoiceController.h

VoiceController.cpp

You may also reuse your earlier class files from your other project.

Suggested Class
VoiceController
This class should help organize the speech command logic.

Responsibilities may include:

checking which command was recognized

mapping commands to actions

calling functions in your existing project

printing feedback to the Serial Monitor

You may create more than one new class if needed.

What Your Program Must Do
Your program should:

use the Arduino Nano 33 BLE Sense speech recognition tutorial as the starting pointLinks to an external site.

recognize at least three spoken commands (they can be the commands from the template in the tutorial)

connect those commands to meaningful actions in your earlier Arduino project

reuse and extend code from your earlier assessment

include at least one class in separate .h and .cpp files

print recognized commands and actions to the Serial Monitor

Step-by-Step Instructions
Step 1: Set Up Speech Recognition
Follow the Arduino Nano 33 BLE Sense speech recognition tutorial to get voice recognition working on your board.

Use the tutorial as your starting point, then modify it so it works with your own project.

Step 2: Open Your Previous Arduino Project
Start with the Arduino project you already created earlier in the semester.

Review:

what the project currently does

what actions can be triggered

which parts of the program would make sense to control with voice commands

Step 3: Choose Commands That Fit Your Old Project
Pick at least three commands that make sense for your existing system.

Example command sets
For a music or buzzer project:

play

stop

next

For a mode-based project:

start

reset

mode

For a motion or response system:

left

right

stop

Step 4: Design the Integration
Think about how each recognized command will affect your project.

Fill in something like this before coding:

Voice Command	Action in My Project
start	begins the sequence
stop	stops all outputs
reset	returns to default mode
You can turn that into a short planning section in the lab instead of a table if you want.

Step 5: Create a VoiceController Class
Create a class to handle the command logic.

For example, it might contain methods such as:

handleCommand()

runStartCommand()

runStopCommand()

runResetCommand()

This class should connect voice input to your existing project code.

Step 6: Modify Your Existing Project
Add voice recognition so that your old Arduino project can now respond to speech.

You should not remove your old project behavior.
You are extending it.

For example:

a voice command may call functions that already existed

a new command may activate a mode from your original project

voice may replace or supplement a button press

Step 7: Test and Tune
Test your program by speaking your commands clearly.

Check whether:

the correct command is recognized

the correct action happens

your original project still works correctly

the Serial Monitor clearly shows what is happening

Program Requirements Checklist
Your lab must include:

Arduino Nano 33 BLE Sense

use of the official speech recognition tutorial as a starting pointLinks to an external site.

integration with your earlier Arduino assessment project

at least 3 voice commands

at least 3 meaningful actions tied to your existing project

at least 3 classes in .h and .cpp files

readable and commented code

Serial Monitor output showing command recognition

Challenge Extensions (Optional)
If you finish early, try one or more of these:

add more commands

add a command that changes modes

create a help command

count how many times each command is spoken

log the current mode to the Serial Monitor

allow both voice input and sensor/button input

improve the class design by separating recognition from project behavior

Reflection Questions (Required)
Answer briefly:

What project did you start with?

What voice commands did you add?

What actions did those commands trigger?

How did this lab change or improve your original project?

What was harder: traditional sensor logic or adding speech recognition?

How does this lab show the difference between regular programming and machine learning?

What to Turn In
Submit:

your updated Arduino main file

all .h and .cpp files

a short description of your original project

screenshot of the Serial Monitor showing recognized commands

photo or short video of the project responding to voice commands

reflection answers
