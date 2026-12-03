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
1. Open the Houdini Command Line
2. Compile with ```vcc -O vop -l ledsphere_surface_lens.hda ledsphere_surface_lens.vfl```

## Houdini Setup:
### Houdini Stage setup:
Center your object/simulation/sphere at the world origin.
In the *Stage* context, create a camera and center it at the world origin.
![image](https://github.com/bshellenback/tamu-ledsphere-projection/blob/main/readme_images/makecamera.png)

### Set up camera: 
1. Create a material network in the *Stage* context. Inside the material network, search for ledsphere_surface_lens and add it to the network.
![image](https://github.com/bshellenback/tamu-ledsphere-projection/blob/main/readme_images/Screenshot%202026-12-03%20120450.png)
![image](https://github.com/bshellenback/tamu-ledsphere-projection/blob/main/readme_images/lensshader.png)

2. Assign the lens material to the camera: 
    1. Navigate to the Karma tab in the camera node parameters.
    2. Press Set and Create, and enable "Use Lens Shader"
    3. Press Set and Create, and paste the path to the ledsphere_surface_lens in your Material network
    ![image](https://github.com/bshellenback/tamu-ledsphere-projection/blob/main/readme_images/camerasettings.png)
    ![image](https://github.com/bshellenback/tamu-ledsphere-projection/blob/main/readme_images/camerauselensshader.png)
    ![image](https://github.com/bshellenback/tamu-ledsphere-projection/blob/main/readme_images/camerasetlenspath.png)

### Set up render settings:
1. Create a *Karma Render Settings* node, and set the "Engine Settings" to CPU Parameters. XPU rendering does not work with Karma lens shaders. Set the viewport render view to CPU to see the output in your viewport.
2. In the *Karma Render Settings*, set the resolution to 1536*782px or a multiple of those values.
    ** We are pretty certain the physical aspect ratio of the sphere is 1536*782 pixels. You can test higher resolutions, however, it may not have any effect on the final look on the sphere.
3. Set the *Karma Render Settings* "Camera" parameter to the path to the camera we created with the lens shader.
![image](https://github.com/bshellenback/tamu-ledsphere-projection/blob/main/readme_images/rendersettings.png)


Add your SOP networks, Karma materials, lighting, etc. to the stage.

At this point, the CPU render should be projected into an equirectangular format. The projection looks in from the outside 


## Touch Designer

General setup with touch designer we bring in the movie file. We then use Katan mapper to map it too the resolution of 1538x782 with an offset to the pivot of -178 by 145. Then you pipe it into an out node and window node. 





Technical information about sphere:
In case necessary the sphere uses AutoLed V3.0 for its bios control. Do not mess with this unless you know what you are doing. The USB port on the sphere only connects to control the BIOs. For display you must use the HDMI.




## Contributors: 

VIZA 628 class, Fall 2026
Professor: Michael Gayk