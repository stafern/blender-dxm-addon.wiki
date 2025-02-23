Note on EDF model(mdb) editing.<br><br>
So far, the results are summarized based on the confirmation results in EDF5.<br>
I did the same verification in EDF6 and it seemed to work the same way for mesh and bone manipulation.<br>
However, it was not yet practical due to shader issues.<br><br>
The writer has no general 3D modeling experience, so please point out any errors.<br>

# Tools
* [Unnamed EDF Tool](https://github.com/AUK233/edf-tools)
> Can decompress and compress mrab and rab files into model files.<br>
> Can decompress and compress mdb files(EDF4.1,EDF5,EDF6) in xml file format.<br>
> Can decompress and compress cas files in xml file format.<br>
> Bone remapping and model scaling tools appear to be available(although I'm not sure how to use them).
* [Blender MDB Plugin](https://github.com/Smileynator/blender-mdb-addon)
> Can import and export mdb files in Blender.
* [Blender DXM Plugin](https://github.com/stafern/blender-dxm-addon)
> Can import dxm files(EDF2017) in Blender.

# 0.Exercise: simply add a mesh
0-1. Import the base model file.<br>
It might be a good idea to export as is without doing anything first and see if the game can be loaded.<br><br>
0-2. Try adding a mesh. ~~It can be anything.~~<br>
Cylinder and Cone seem to cause errors on output.

![gif01](https://github.com/user-attachments/assets/785b8c90-66de-4779-b86f-93a5122692b4)<br>
0-3. Parent the added mesh to the base model.(Drag and drop while holding Shift)
![gif02](https://github.com/user-attachments/assets/9ee02325-547e-4b9f-9c14-642ea5d23219)<br>
0-4. Set bones and materials on the mesh.
![gif03](https://github.com/user-attachments/assets/091be69b-77be-488d-ade6-b77733c46957)<br>
0-5. Export mdb.<br>
Note that the game will naturally crash if you make the mistake of choosing between EDF5 and EDF6 formats when exporting.<br>
![pic01](https://github.com/user-attachments/assets/83af473b-d267-44f1-ba81-175d4f3d6e6b)<br>
If you want to change the position of the mesh, you can set the origin after moving it.
![gif04](https://github.com/user-attachments/assets/e2b64729-4e5b-4b52-b811-c7877c37c4f9)
![pic02](https://github.com/user-attachments/assets/247e8db5-3526-4a18-bfd8-85a6673d8a55)<br>
Now, the preview display in Blender and the actual display in the game seem to be different.(Only the ICO sphere seems to be able to describe it normally.)<br>
Perhaps to lighten the game process?<br>
![pic08](https://github.com/user-attachments/assets/4e4ef1e6-3a60-4b8b-b9d1-1838035c0332)
![pic09](https://github.com/user-attachments/assets/c151be18-2df2-4e19-8aec-1cb269d49834)<br>
In edit mode, pressing Ctrl + T to triangulate the surface seems to allow for a drawing similar to the preview.<br><br>
![gif20](https://github.com/user-attachments/assets/1a300a36-cd1c-43d4-ac0e-7eca6c8cca7e)
![pic10](https://github.com/user-attachments/assets/7975a638-fc16-4e98-945d-8b22de947ce2)


# Model Swapping
## 1.Model merging
Let's try swapping between mdb files in EDF5.<br>
> Base model: p501_ranger_typeB.mdb in ARMYSOLDIER.mrab<br>
> Additional model: man01.mdb in MAN01.rab<br>

1-1. Import the base model and additional models.<br>
1-2. The bones of the additional model are deleted and the bones of the base model are assigned.<br>
The additional model is then parented to the base model.(Drag and drop while holding Shift)<br>
![gif05](https://github.com/user-attachments/assets/3042bbf5-da41-4883-bc4d-541459fc666c)<br>

## 2.Bone editing and skinning
This item is time consuming, so if you are not familiar with it, skip to **3.Texturing and Exporting**.<br>
[Unnamed EDF Tool](https://github.com/AUK233/edf-tools) seems to have bone remapping tool, so you might want to check that out as well.<br><br>
2-1. First, understand where exactly each vertex group indicates.<br>
![gif06](https://github.com/user-attachments/assets/d1c2b46b-6a3e-416b-b117-5090f7fe23a1)<br>
![gif07](https://github.com/user-attachments/assets/615c292a-0683-40fb-b322-7b1a828a3d00)<br>
2-2. Swap, create new, and rename vertex groups to match vertex groups that are similar in name and position, as shown in the table.<br>
![fig02](https://github.com/user-attachments/assets/d53dd294-f2e2-43e3-b34c-87e59f7f9786)<br>
![gif08](https://github.com/user-attachments/assets/fbdf1c6b-35db-49e4-8c5b-d940a423051e)<br>
![gif09](https://github.com/user-attachments/assets/b78778b9-2ab4-469a-b4d9-24bb36c9bac8)<br>
2-3. The newly added vertex group is empty, so it may be necessary to assign it.<br>
**However, this item should be skipped because it caused problems in this example.**<br>
![gif11](https://github.com/user-attachments/assets/ef28f9e0-a3e9-4339-aca0-0456beec70be)<br>
2-4. The next step is to move the bones to fit the mesh of the additional model.<br>
(Press the N key to bring up the sidebar.)<br>
![gif12](https://github.com/user-attachments/assets/48dc565d-3ec1-4eac-8cd7-769eb5ecbf8d)<br>
![gif13](https://github.com/user-attachments/assets/1d895694-ec88-4201-b3ec-a4be57586beb)<br>
![gif14-2](https://github.com/user-attachments/assets/fd4f39a6-586c-4e41-a8c1-d3a0fefa1f16)


## 3.Texturing and Exporting
3-1. Once you have done this, it is OK to have the MDB exported, but remember to put the textures in the folder before creating the mrab file.<br>
![fig03](https://github.com/user-attachments/assets/e99260f2-5d53-4e64-8345-888ab464c05b)<br>
3-2. Even if you only use textures for either the base model or the additional model, the image data is still in Blender and should be deleted.<br>
![gif16](https://github.com/user-attachments/assets/dd4bd07e-f645-41b4-9c29-2488f412eda5)<br>
3-3. Anyway, the model should finally be loadable.<br>
If you had skipped section 2 and deleted the vertex group, you would see a T-pose model.<br>
![pic03](https://github.com/user-attachments/assets/9504d027-72ed-4b2e-ab16-28c0779fc9c0)<br>
3-4. If it seems to load without problems, the mesh of the base model can be erased.<br>
![gif15](https://github.com/user-attachments/assets/3b393184-6d04-4d19-b3f2-d1be6d2bb65d)<br>
3-5. Completed.(The beam is coming out of their stomach because of the extra steps I took in 2-3.)<br>
![pic04](https://github.com/user-attachments/assets/46a68bd3-7961-40f4-a398-19950d5809bf)<br>


## 4.Other
### The problem of beams coming out of the model
The cause is not yet known. If the cause is that you applied a vertex group, you can remove it.<br>
If the cause is unknown, the last resort is to convert the mdb file to xml and set BLENDWEIGHT to 1,0,0,0.<br>
Note that this method may solve the problem, but the smoothness of the animation will be lost.<br>
![fig04](https://github.com/user-attachments/assets/a3be138f-f792-4b58-9815-ec3e1bca32aa)<br>
![pic05](https://github.com/user-attachments/assets/f81e5c21-f228-48e9-81db-a1d6d5b6f35e)

### How to change model size
In object mode, change the scale of meshes and bones.<br>
With the mesh or bone selected, press Ctrl + A and select Scale to apply it.<br>
![gif19](https://github.com/user-attachments/assets/884a0612-a5a7-44c5-8935-92c3793538b0)
When MDB exported and loaded, it was only fattened up and not scaled.<br>
![pic06](https://github.com/user-attachments/assets/7cdfaa4d-3717-4dbf-a2eb-27768dbf1f8c)<br>
In fact, it is necessary to edit the CAS (CANM) file as well as the MDB.<br>
It would be nice if CAS file editing could be done in Blender, but it seemed difficult.<br>
So I think the tentative approach would be to have the CAS converted to xml and have them use a tool I created a long time ago. ([discord link](https://discord.com/channels/207292314064781312/599213952865665044/1185841393579593811))<br>
[Unnamed EDF Tool](https://github.com/AUK233/edf-tools) seems to have a model scaling tool, so you might want to check that out as well.

If there is an easier way, I will update to that.<br>
![pic07](https://github.com/user-attachments/assets/2be63db9-044a-4a10-acba-9b6a0214946e)

### How to Edit Animation(under construction)
I will try to edit CANM in Blender and if I can do it, I will leave a note about it.

