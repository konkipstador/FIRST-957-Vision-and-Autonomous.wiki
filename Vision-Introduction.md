# Introduction to Vision
Vision is not an easy task to accomplish, especially if you are a rookie team or a rookie yourself attempting to learn the ins and outs of vision and autonomous to help your team in the years to come. Each season, the autonomous period gains more and more important in ranking, and can be the deciding factor in picking or getting picked for the final rounds in FRC.

This guide will attempt to simplify the task of programming an efficient and reliable camera system that can perform tasks in autonomous. Fortunately, many of the libraries given to you are WPI libraries that can communicate with the RoboRio. These include Network Tables and OpenCV.

## The Overall System
If your team chooses to use an external processor, this means that your robot system will have 3 computers: The Driver Station, the RoboRio, and finally, your processor of choice. There are many choices to choose from, from the NVidia Jetson and the Kangaroo mini PC. The processor that this team uses is the Raspberry Pi. Therefore, all instructions will pertain to the Pi, as it is cheap, small, and gets the job done, however small modifications can be made to instructions to have it work with other computers. From here on out, the term “Pi” will be a blanket term for external processors.

The Pi will have to create a camera server that the Driver Station will connect to and stream live video from the robot. The Pi will also have to send information to the RoboRio for it to calculate movements during autonomous. If you have multiple cameras, you will have to stream multiple streams to the Driver Station or condense them into one stream that activates the desired camera when asked to. The latter is recommended due to bandwidth issues. One autonomous camera equipped with a LED light ring is sufficient.

## GRIP
The Graphically Represented Image Processing engine (GRIP) is your friend. The basic premise of GRIP is that it generates code based on camera inputs, and gives you a lot of options for filtering out noise in a camera stream. GRIP generated code then can be ran in a separate class and called whenever you want to process an image.

(Download Link https://github.com/WPIRoboticsProjects/GRIP/releases)
