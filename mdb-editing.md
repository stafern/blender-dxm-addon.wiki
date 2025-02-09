Note on EDF model(mdb) editing.<br>
So far, the results are summarized based on the confirmation results in EDF5.<br>
I heard that there is a tool for EDF6 as well, and will check it out later.<br>
The writer has no general 3D modeling experience, so please point out any errors.<br>

# Tools
* [Unnamed EDF Tool](https://github.com/AUK233/edf-tools)
> Can decompress and compress mrab and rab files into model files.<br>
> Can decompress and compress mdb files(EDF4.1,EDF5,EDF6) in xml file format.
* [Blender MDB Plugin](https://github.com/Smileynator/blender-mdb-addon)
> Can import and export mdb files in Blender.
* [Blender DXM Plugin](https://github.com/stafern/blender-dxm-addon)
> Can import dxm files(EDF2017) in Blender.

# Basics
Basically, only the mesh of the base model file is edited, and bones and materials are used as is.<br>
In other words, bone and material information should be removed from the model to be added.<br>
It may be possible to have multiple bone and material information in a single model file, but to avoid crashes, this is the way to do it.<br>
![fig01](https://github.com/user-attachments/assets/163f2919-42fc-42f3-a426-019a3bd6c4c6)

# Exercise: simply add a mesh
1. Import the base model file.<br>
It might be a good idea to export as is without doing anything first and see if the game can be loaded.
2. Try adding a mesh. It can be anything.
![gif01](https://github.com/user-attachments/assets/785b8c90-66de-4779-b86f-93a5122692b4)
3. Parent the added mesh to the base model.
![gif02](https://github.com/user-attachments/assets/9ee02325-547e-4b9f-9c14-642ea5d23219)
4. Set bones and materials on the mesh.
![gif03](https://github.com/user-attachments/assets/091be69b-77be-488d-ade6-b77733c46957)
5. Export mdb.<br>
![pic01](https://github.com/user-attachments/assets/83af473b-d267-44f1-ba81-175d4f3d6e6b)<br>
Now I don't know why there are transparent areas in the textures.<br><br>
If you want to change the position of the mesh, you can set the origin after moving it.
![gif04](https://github.com/user-attachments/assets/e2b64729-4e5b-4b52-b811-c7877c37c4f9)
![pic02](https://github.com/user-attachments/assets/247e8db5-3526-4a18-bfd8-85a6673d8a55)

# Bone editing and skinning
under construction
# Texturing and Exporting
under construction
# Troubleshooting
under construction



