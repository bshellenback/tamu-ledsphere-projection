# tamu-ledsphere-projection


# Sphere: Rendering Process 
## Houdini 21
The goal of the process in Houdini is to render an equirectangular projection of the Houdini stage using the Karma renderer. This process allows the user to create a simulation on an actual sphere in the Houdini environment, and then render out using a polar lens. This is similar to how maps of the Earth are mapped into 2d space using equirectangular distortion:

![image](https://github.com/bshellenback/tamu-ledsphere-projection/blob/main/readme_images/wikiimages-earth-11048.jpg)

A similar process can be used for other DCC software.
To fit it onto the sphere, the final resolution should be an **aspect ratio of: 1.9641**
**The physical resolution of the sphere/final image output: 1536*782px**


Starting from Houdini ver.21

## LEDsphere_surface_lens.hda: 
This HDA creates a modified version of the default Karma Physical Lens with polar projection. Where the original lens projected from the camera’s origin outward (projecting as if inside the sphere), the HDA projects from outward towards the camera (projecting as if outside the sphere). 
### How to install: 
1. Download ledsphere_sufrace_lens.hda
2. Copy the HDA to your OTLs folder in your Houdini version (C:\Users\{username}\Documents\houdini{version xx.x}\otls) 
    Create the otls folder if it doesn’t exist. It must be in the otls directory, not embedded to the project, as HUSK.exe can’t find it if its only embedded into the file itself!
    Or, add the location of the HDA to your HOUDINI_OTLSCAN_PATH in houdini.env.

Or (if it doesn’t work), download the .vfl and compile to your version of Houdini: 
(Windows)
1. Open the Houdini Command Line
2. Run ``` cd C:\path\to\the\vfl\file```
2. Compile with ```vcc -O vop -l ledsphere_surface_lens.hda ledsphere_surface_lens.vfl```

## Houdini Setup:
### Houdini Stage setup:
Center your object/simulation/sphere at the world origin.
In the *Stage* context, create a camera and center it at the world origin.
![image](https://github.com/bshellenback/tamu-ledsphere-projection/blob/main/readme_images/houdini/makecamera.png)

### Set up camera: 
1. Create a material network in the *Stage* context. Inside the material network, search for ledsphere_surface_lens and add it to the network.
![image](https://github.com/bshellenback/tamu-ledsphere-projection/blob/main/readme_images/houdini/cameraandmaterialnet.png)
![image](https://github.com/bshellenback/tamu-ledsphere-projection/blob/main/readme_images/houdini/lensshader.png)

2. Assign the lens material to the camera: 
    1. Navigate to the Karma tab in the camera node parameters.
    2. Press Set and Create, and enable "Use Lens Shader"
    3. Press Set and Create, and paste the path to the ledsphere_surface_lens in your Material network
    ![image](https://github.com/bshellenback/tamu-ledsphere-projection/blob/main/readme_images/houdini/camerasettings.png)
    ![image](https://github.com/bshellenback/tamu-ledsphere-projection/blob/main/readme_images/houdini/camerauselensshader.png)
    ![image](https://github.com/bshellenback/tamu-ledsphere-projection/blob/main/readme_images/houdini/camerasetlenspath.png)

### Set up render settings:
1. Create a *Karma Render Settings* node, and set the "Engine Settings" to CPU Parameters. XPU rendering does not work with Karma lens shaders. Set the viewport render view to CPU to see the output in your viewport.
2. In the *Karma Render Settings*, set the resolution to 1536*782px or a multiple of those values.
    ** We are pretty certain the physical aspect ratio of the sphere is 1536*782 pixels. You can test higher resolutions, however, it may not have any effect on the final look on the sphere.
3. Set the *Karma Render Settings* "Camera" parameter to the path to the camera we created with the lens shader.
<img src="https://github.com/bshellenback/tamu-ledsphere-projection/blob/main/readme_images/houdini/rendersettings.png" width="200"/>


Add your SOP networks, Karma materials, lighting, etc. to the stage.

At this point, the CPU render should be projected into an equirectangular format. 

![image](https://github.com/bshellenback/tamu-ledsphere-projection/blob/main/readme_images/houdini/viewportexample.png)
![image](https://github.com/bshellenback/tamu-ledsphere-projection/blob/main/readme_images/houdini/renderexample.png)

## Touch Designer

General setup with touch designer we bring in the movie file. We then use Katan mapper to map it too the resolution of 1538x782 with an offset to the pivot of -178 by 145. Then you pipe it into an out node and window node. 

We chose to use TouchDesigner to map the output video to the sphere, however, this task can be done in other software. Because of how the LED sphere crops video input, the equirectangular output from Houdini needs to be moved into the correct region that is displayed on the sphere.

### Touch Designer Scene
1. Download the LEDSphereMapping_TD.toe file. This file was created in TouchDesigner 2025.33230
2. Click on the first node in the chain, "MovieFileIn". Navigate to the parameters window and link the file path of your movie file into the "File" parameter.
![image](https://github.com/bshellenback/tamu-ledsphere-projection/blob/main/readme_images/touchdesigner/inputmoviefile.png)
3. Navigate to the "Window" node and click on it to view its parameters.
![image](https://github.com/bshellenback/tamu-ledsphere-projection/blob/main/readme_images/touchdesigner/displaysettings1.png)
To make it easier to edit in TouchDesigner while your video is displayed on the sphere, navigate to your computer's settings, and set to "Extend Display" (not a mirrored display). Back in TouchDesigner, set the "Display" parameter in the "Window" node to 1 (your second display, which is the sphere).
![image](https://github.com/bshellenback/tamu-ledsphere-projection/blob/main/readme_images/touchdesigner/displaysettings2.png)
Navigate to the "Open/Close" tab at the top of the parameter window. Click "Open" in the "Open as a Separate Window" parameter to display your project on the sphere.
![image](https://github.com/bshellenback/tamu-ledsphere-projection/blob/main/readme_images/touchdesigner/displaysettings3.png)

You can also export a recording of the mapped video from TouchDesigner. Pressing F11 on Windows forces the video into true fullscreen, which maps correctly onto the sphere.


### Kantan Mapper
If the project is not mapping properly to the sphere, you can edit the Kantan mapper settings.
1. The scale is set to 1538 x 782 px, which allows for 2 pixels of overflow.
2. We found that the exact translation the 



## Technical information about sphere:
The sphere uses AutoLed V3.0 for its bios control. We recommend that you do not mess with this unless you know what you are doing. The USB port on the sphere only connects to control the BIOs. For display you must use the HDMI.




## Contributors: 

VIZA 628 class, Fall 2026
Professor: Michael Gayk