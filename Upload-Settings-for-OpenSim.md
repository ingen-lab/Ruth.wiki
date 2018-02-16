# Ruth2.0 Mesh Body Parts Upload Settings
The following are upload settings used for our OpenSim release. Although there are many opinions on how to correctly upload a _**rigged Collada mesh file**_, the settings used for our release was chosen to provide the lowest Avatar Rendering Complexity possible while maintaining the integrity and quality of the mesh asset.

## r2BODY_AlphaCut_linkset.dae
The Collada upload file is made up of 8 upper-body parts plus 18 lower-body parts and uploaded as a linkset.

### Level of Detail Settings (LOD)
* **High** - actual triangles/vertices count from the *.dae file
* **Medium** - default viewer recommendation
* **Low¹** - zero (0)
* **Lowest¹** - zero (0)

_¹ custom LOD settings for avatar attachment often referred to as the LOD Trick. Has to do with the viewer ignoring the low and the lowest LOD for avatar attachments. I still can't find any documentation of this but I have conducted several experiments that have proven this to work. It reduces the ARC of a mesh attachment._

![](https://github.com/Outworldz/Ruth/blob/master/Mesh/Avatar%20Ruth/Current%20Release/Textures/r2BODY_AlphaCut_Linkset_LOD.JPG)

### Physics Settings
* In OpenSim, ubODE PE requires that you select a physics level of detail for your mesh. [OS Reference](http://opensimulator.org/wiki/How_To_Upload_Mesh)
* When uploading a linkset, do not use a cube for collision shape.
* I used the Physics LOD Medium because I usually process the linkset in-world to rename each link and arrange the link order.

![](https://github.com/Outworldz/Ruth/blob/master/Mesh/Avatar%20Ruth/Current%20Release/Textures/r2BODY_AlphaCut_Linkset_PHYSICS.JPG)

### Upload Option Settings
* Select or check the Include Skin Weight checkbox.

![](https://github.com/Outworldz/Ruth/blob/master/Mesh/Avatar%20Ruth/Current%20Release/Textures/r2BODY_AlphaCut_Linkset_OPTIONS.JPG)


## r2FEET_flat_toenail_linkset.dae
The Collada file is made up of one pair of rigged flat feet and the toenail created by Sundance Haiku

### Level of Detail Settings (LOD)
* **High** - actual triangles/vertices count from the *.dae file
* **Medium** - default viewer recommendation
* **Low¹** - zero (0)
* **Lowest¹** - zero (0)