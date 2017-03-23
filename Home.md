# __**Autonomous and Vision**__

This repository is dedicated to storing vision code created by Team 957 that other teams can learn from as they please. This will eventually grow to include our team's vision programs (specifically Robot Autonomous classes and external processor code).  When completed, at least.

## WPI code credit
This code is based on the WPI code provided at https://github.com/wpilibsuite/VisionBuildSamples/releases. The WPI code is walked through at http://wpilib.screenstepslive.com/s/4485/m/24194/l/687863-off-board-vision-processing-in-java. The code I have committed is a slimmed down version of that code, but should work out of the box with little confusion. All you have to do is plug in a USB camera to your platform of choice, set your team number in the Main.java file, and choose the system you are developing for in the build.gradle file. The WPI readme is still available inside the code itself to serve as extra help in case it is beneficiary.

I have noted that, in all my cases, at least, the gradlew file (not .bat) automagically has permissions set so no one can execute the file. Please change all permissions to All Users or Owner Only.