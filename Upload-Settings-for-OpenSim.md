# Ruth2.0 Mesh Body Parts Upload Settings
The following are upload settings used for our OpenSim release. Although there are many opinions on how to correctly upload a _**rigged Collada mesh file**_, the settings used for our release was chosen to provide the lowest Avatar Rendering Complexity possible while maintaining the integrity and quality of the mesh asset.

## r2BODY_AlphaCut_linkset.dae
The Collada upload file is made up of 8 upper-body parts plus 18 lower-body parts and uploaded as a linkset.

### Level of Detail Settings (LOD)
* **High** - 			Triangles: 11444 	Vertices: 8442
* **Medium** - 			Triangles: 5563 	Vertices: 4960
* **Low¹** - 			Triangles: 201 		Vertices: 275
* **Lowest¹** - 		Triangles: 201 		Vertices: 273

High LODS comes from the *.dae file's actual triangle & vertices counts.
Medium to Lowest LODS are generated based on an error threshold or a triangle limit value either assigned by the viewer or manually entered by the user.

_¹ Custom LOD settings for avatar attachment often referred to as the LOD Trick. By using zero(0) Triangle Limit for the Low and the Lowest LOD, a minimum triangle & vertices counts are assigned to the mesh asset and since the viewer ignores the Low and the Lowest LOD for avatar attachments, a much lower Avatar Rendering Complexity is achieved._

![](https://github.com/Outworldz/Ruth/blob/master/Photos/wiki_upload/wiki_r2BODY_alphacut_linkset_LOD.jpg)

### Physics Settings
In OpenSim, ubODE PE requires that you select a physics level of detail(Step 1 - physics tab) for your mesh.
Since Avatar attachments do not use collision shapes, you can select a low setting here. I selected the Physics LOD Low.

**IMPORTANT:** Do not use or click the *Analyze* button (Step 2) when uploading to OpenSim. 

**IMPORTANT:** When uploading a *linkset* to OpenSim, do not use a cube for collision shape.
![](https://github.com/Outworldz/Ruth/blob/master/Photos/wiki_upload/wiki_r2BODY_alphacut_linkset_PHYSICS.jpg)

### Upload Option Settings
* Select or check the Include Skin Weight checkbox.

![](https://github.com/Outworldz/Ruth/blob/master/Photos/wiki_upload/wiki_r2BODY_alphacut_linkset_uOPTIONS.jpg)



***


## r2FEET_flat_toenail_joined.dae
One piece rigged pair of feet that uses Sundance Haiku's mesh toenails. The toenails use face 0 & 1 and the feet use face 2 to 7.

### Level of Detail Settings (LOD)
* **High** - 			Triangles: 6032 	Vertices: 3899
* **Medium** - 			Triangles: 3015 	Vertices: 2048
* **Low¹** - 			Triangles: 9 		Vertices: 11
* **Lowest¹** - 		Triangles: 9 		Vertices: 11

![](https://github.com/Outworldz/Ruth/blob/master/Photos/wiki_upload/wiki_r2FEET_flat_toenail_joined_LOD.jpg)