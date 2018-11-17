## VR Look Input
The VR camera is mostly from Google’s VR SDK for Unity. Since I mostly knew nothing about VR setup, Google’s documentation was helpful in teaching me about how to setup a VR environment. Additional tutorials on Youtube also helped with implementing features that I will cover.

To start setting up a VR environment for Android build, I followed the instructions on the Google VR documentation page. I downloaded and installed the Google VR Unity Package into our Unity Project and configured the Project settings to support the Google Cardboard SDK. Once this is done, you are ready to create the VR camera for our scene.

A lot of testing was done to understand how Google’s VR Camera worked. I had to experiment around with the prefabs used in their Demo scene and read the documentation inside the code in their scripts. To use the camera, you will have to replicate the setup Google has in their Demo scene with the exception of specific prefabs that is only related to that scene.

The VR Camera requires these prefabs:
1. GvrControllerMain
2. GvrEventSystem
3. GvrHeadset
4. GvrEditorEmulator
5. GvrControllerPointer (as a child of a Player object)
6. GvrReticlePointer (as a child of the Main Camera)

GvrControllerMain and GvrEditorEmulator are for camera control testing inside the editor. You will need this when testing the game inside the editor. Testing straight to an Android device is possible with the prefab, GvrInstantPreviewMain, however I faced connection problems with the prefab, so it’s better to test any changes on the editor.  
GvrHeadset is the main script that initialises a headset display.  
GvrEventSystem handles the event system for any raycast performed.  
GvrReticlePointer creates the reticle seen in the game for the player to use and GvrControllerPointer performs the raycasting function. Raycasting is when the camera fires a laser to detect any object that comes in contact with it so that you can interface with said object.

![VR Camera Setup](https://i.imgur.com/JjoOSSZ.png)
_VR Camera Setup_

Your Scene Hierarchy should look similar to this once you have your VR Camera ready.

With the VR camera completed, we now have to make the view look like a camera frame and include the game elements so that the player knows how well they are doing and how much time they have left. We start off by using Unity Canvas object, which will hold every 2D element in the game which will be displayed through our camera.

For the camera frame, you can make this in any photo editing software, such as Paint or Photoshop. I created a simple camera frame using Photoshop and ensured that the background is transparent and the image is exported as a PNG file (to keep transparency). Once the image is completed, it can be imported into Unity as an Asset. Change the texture type from “Default” to “Sprite (2D and UI)” and the camera frame is ready to be implement.

I placed the Canvas object as a child of the Main Camera since it is mostly used for all the 2D GUI elements for the camera. Next, set the Render Mode to “Screen Space - Camera” and set the Render Camera field to our Main Camera object inside the scene. This will cause the Canvas to be always viewed in front of our camera. After this, create an Empty Object under our Canvas object and name it “Game Panel”. This is used to contain camera frame and any information related to the game while it’s running. Then, inside this Game Panel, I created:
* An Image object for our camera frame image
* Text objects called “scoreText” and “timerText” to hold the player’s score and time left respectively 

For our Image object, drag and drop the camera frame image into the Source Image field and our camera frame should be displayed in front of our camera. The camera frame will not be accurate in size so you will need to resize the image to fit the player’s view appropriately, especially for Cardboard view. I then repositioned this nicely above the camera frame to ensure that player is able to see the information clearly. A placeholder text of “Score: 0” and “Time: 60” is inputted in the respective text fields first, but it will be updated while the game is running and I will explain how to update it in the next section. 

Important: Ensure that for all 2D elements in the canvas, the “Raycast Target” option is unchecked. This makes sure that the raycasting done is not blocked by any 2D elements and hits the target objects as intended. This option is supposed to be unchecked for every 2D element explained further in this documentation as well.

![The Final Product](https://i.imgur.com/g0ojJiS.png)
_The Final Product_


