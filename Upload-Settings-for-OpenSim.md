# Ruth2.0 Mesh Body Parts Upload Settings
The following are upload settings used for our OpenSim release. Although there are many opinions on how to correctly upload a _**rigged Collada mesh file**_, the settings used for our release was chosen to provide the lowest Avatar Rendering Complexity possible while maintaining the integrity and quality of the mesh asset.

## r2BODY_AlphaCut_linkset.dae
The Collada upload file is made up of 8 upper-body parts plus 18 lower-body parts and uploaded as a linkset.

### Level of Detail Settings (LOD)
* **High** - actual triangles/vertices count from the *.dae file
* **Medium** - default calculation from viewer
* **Low¹** - zero (0)
* **Lowest¹** - zero (0)

_¹custom LOD settings for avatar attachment often referred to as the LOD Trick. Has to do with the viewer ignoring the low and the lowest LOD for avatar attachments. I still can't find any documentation of this._

![](https://github.com/Outworldz/Ruth/blob/master/Mesh/Avatar%20Ruth/Current%20Release/Textures/r2BODY_AlphaCut_Linkset_LOD.JPG)



