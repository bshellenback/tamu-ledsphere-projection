# tamu-ledsphere-projection


# Sphere: Rendering Process 
## Houdini 21
The goal of the process in Houdini is to render an equirectangular projection of the Houdini stage. This process allows the user to create a simulation on an actual sphere in the Houdini environment, and then render out using a polar lens. This is similar to how maps of the Earth are mapped into 2d space using equirectangular distortion:

![image](https://github.com/bshellenback/tamu-ledsphere-projection/blob/main/wikiimages-earth-11048.jpg)
To fit it onto the sphere, the final resolution should be an **aspect ratio of: 1.9641**
**The physical resolution of the sphere/final image output: 1536*782px**


Starting from Houdini ver.21
### General stage setup:
Center your object/simulation/sphere at the world origin.
In the Stage, center your camera at the world origin.
## LEDsphere_surface_lens.hda: 
This HDA creates a modified version of the default Karma Physical Lens with polar projection. Where the original lens projected from the camera’s origin outward (projecting as if inside the sphere), the HDA projects from outward towards the camera (projecting as if outside the sphere). 
### How to install: 
Download this HDA: 
Or (if it doesn’t work), download this .vfl and compile to your version of Houdini:
Compilation instructions:
Copy the HDA to Documents/houdini{yourversion}/otls
Create the otls folder if it doesn’t exist. It must be in the otls directory, not embedded to the project, as the renderer can’t find it if its only embedded into the file itself!


Install HDA as asset in file
Create Scene Camera
Create material network
Add LEDSphere_lens node (searchable after installing library)
assign lens node to Camera in Karma tab
switch to CPU render to verify
Rendering
Add .hda file to /otls folder in Houdini(current version file)
otls folder typically found in Documents/Houdini(current ver.)
If otls folder doesnt exist, one can be created w/ the same name in the Houdini folder
Close and reopen houdini
Render with karma setup, make sure Camera with applied material is selected 







Touch Designer

General setup with touch designer we bring in the movie file. We then use Katan mapper to map it too the resolution of 1538x782 with an offset to the pivot of -178 by 145. Then you pipe it into an out node and window node. 





Technical information about sphere:
In case necessary the sphere uses AutoLed V3.0 for its bios control. Do not mess with this unless you know what you are doing. The USB port on the sphere only connects to control the BIOs. For display you must use the HDMI.




## Contributors: 

VIZA 628 class, Fall 2026
Professor: Michael Gayk