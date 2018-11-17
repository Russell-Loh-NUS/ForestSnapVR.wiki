## VR Look Input
The VR camera is mostly from Google’s VR SDK for Unity. Since I mostly knew nothing about VR setup, Google’s documentation was helpful in teaching me about how to setup a VR environment. Additional tutorials on Youtube also helped with implementing features that I will cover.

To start setting up a VR environment for Android build, I followed the instructions on the Google VR documentation page. I downloaded and installed the Google VR Unity Package into our Unity Project and configured the Project settings to support the Google Cardboard SDK. Once this is done, you are ready to create the VR camera for our scene.

A lot of testing was done to understand how Google’s VR Camera worked. I had to experiment around with the prefabs used in their Demo scene and read the documentation inside the code in their scripts. To use the camera, you will have to replicate the setup Google has in their Demo scene with the exception of specific prefabs that is only related to that scene.

The VR Camera requires these prefabs:
GvrControllerMain
GvrEventSystem
GvrHeadset
GvrEditorEmulator
GvrControllerPointer (as a child of a Player object)
GvrReticlePointer (as a child of the Main Camera)

GvrControllerMain and GvrEditorEmulator are for camera control testing inside the editor. You will need this when testing the game inside the editor. Testing straight to an Android device is possible with the prefab, GvrInstantPreviewMain, however I faced connection problems with the prefab, so it’s better to test any changes on the editor.
GvrHeadset is the main script that initialises a headset display.
GvrEventSystem handles the event system for any raycast performed.
GvrReticlePointer creates the reticle seen in the game for the player to use and GvrControllerPointer performs the raycasting function. Raycasting is when the camera fires a laser to detect any object that comes in contact with it so that you can interface with said object.
![](https://drive.google.com/file/d/1kAMQ70gwR_nRxYVu3TSLGdThgrfszrwz/view?usp=sharing)

