Handy 3D Scanner is an application to easily capture the pointclouds, so this document is about the capture itself.

## How to start
First of all you need to run the application and connect your Intel RealSense D400 camera - you can read about that here: [[HOWTO: Connect camera and Issues]]. When you connected the camera and see the stream - you can continue.

## Capturing pointcloud
Capture interface is quite simple and looks like the usual photo application:
[[doc/capture_screen_streaming_info.png|alt=Capture screen with depth stream and info]]

Let's check what do we have on the Capture tab:
* In the center you can see the colored depth stream from the connected camera
1. *USB protocol field* - allows you to determine, that camera is connected or not and what the speed is supported
2. *Axis & position* - important field allows you to see how the camera is tracking it's position.
    * It's using OpenGL coordinate system (X - left to right, Y - bottom to top, Z - far to near).
    [[doc/opengl_coordinate_system.png|alt=OpenGL coordinate system]]
    * 2 modes are supported: `Gyroscope` (using embedded phone gyro, only limited rotation supported) and `ARCore` (using a number of sensors including the phone camera, both rotation & position supported).
    * Numbers on the top displaying the current camera position in 3d world (only for ARCore mode)
    * To reset the position - tap on the axis and capture will use current direction & position for captured pointclouds as started point of the session.
3. *Capture statistics* - shows parameters of the current stream:
    * `fps` - frames per second, how much frames you can see on the screen. Affected by the USB connection speed, stream resolution, power of your CPU, applied filters and so on...
    * `fwt` - frame wait time, how much time (nsec) worker waiting for the next frame from the camera.
    * `fpt` - frame processing time, how much time (nsec) is wasting to process the frame (filters apply basically)
4. *Shutter button* - click on the button to capture the pointcloud you see on the screen.

When you clicking on the shutter button - the pointcloud will be added into the Edit tab Captured point clouds list menu item and you can select it to see. Please check how to here: [[HOWTO: Save and Load the pointcloud]] 

## Positioning
To use positioning features you need to setup your d400 camera properly:
* The phone camera should not be blocked by anything
* D415 is installed on the X axis of the phone.

For example - how I installed d415 on my Samsung Galaxy S8:
[[doc/d415_camera_s8_setup.jpg|alt=D415 camera setup on Samsung S8]]

#### Gyroscope
Almost any phone now have the gyroscope sensor, so it's not a big deal to capture the phone rotation. Gyroscope also using magnetometer to correct the output values - that should be enough for non-precision capturing.

#### ARCore
[ARCore](https://developers.google.com/ar/) is a library that allows to use a number of sensors & the phone camera to combine the real world and 3d AR world together. It provides a number of tools to simplify positioning and binding to the existing objects, so Handy 3D Scanner using it to provide a proper positioning of the camera.

If your phone is [supporting](https://developers.google.com/ar/discover/supported-devices) ARCore - Handy 3D Scanner will ask you to install the required binary packages from google play and will try to init the ARCore library. If initializing will be completed successfully - it will automatically switch from Gyro to ARCore mode.

Positioning of the phone using ARCore is quite good, but also not perfect - there could be an issues or errors in positioning, depending on the current phone camera view - so make sure you're not blocking the camera anyhow and avoiding the quick movements of the phone.