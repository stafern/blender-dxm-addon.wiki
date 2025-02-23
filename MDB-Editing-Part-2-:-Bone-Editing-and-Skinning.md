Let's try swapping between mdb files in EDF5.<br>
> Base model: p501_ranger_typeB.mdb in ARMYSOLDIER.mrab<br>
> Additional model: man01.mdb in MAN01.rab<br>

No | Description | Picture
:--- | :--- | :---:
1 | Import the base model and additional models.| ---
2 | The bones of the additional model are deleted and the bones of the base model are assigned.<br>The additional model is then parented to the base model.(Drag and drop while holding Shift)| ![gif05](https://github.com/user-attachments/assets/3042bbf5-da41-4883-bc4d-541459fc666c)

It is possible to do an MDB export at this point (although it will not show up correctly).<br>
The process from this point forward will take a little longer, so you may want to skip ahead to Part 3 and see if the game can be loaded without crashing.<br>
[Unnamed EDF Tool](https://github.com/AUK233/edf-tools) seems to have bone remapping tool, so you might want to check that out as well.<br>

No | Description | Picture
:--- | :--- | :---:
3 | First, understand where exactly each vertex group indicates. | ![gif06](https://github.com/user-attachments/assets/d1c2b46b-6a3e-416b-b117-5090f7fe23a1)<br>![gif07](https://github.com/user-attachments/assets/615c292a-0683-40fb-b322-7b1a828a3d00)
4 | It may be easiest to view in weight painting mode.<br>Also, by selecting each vertex with the sidebar out, you can see which vertex group is weighted.(Press the N key to bring up the sidebar.) | ![gif22](https://github.com/user-attachments/assets/e94a6a2e-788e-486e-a304-3bad2ecedd06)<br>![gif25](https://github.com/user-attachments/assets/6ee559b4-6149-4861-8a8c-007f1f3a4fb1)
5 | Swap, create new, and rename vertex groups to match vertex groups that are similar in name and position, as shown in the table. | ![fig02](https://github.com/user-attachments/assets/d53dd294-f2e2-43e3-b34c-87e59f7f9786)
6 | Basically, it would be a good idea to correspond vertex groups to each other in the same position on the body.<br>If the name is similar, there is a good chance it can be used as is. | ![gif08](https://github.com/user-attachments/assets/fbdf1c6b-35db-49e4-8c5b-d940a423051e)<br>![gif09](https://github.com/user-attachments/assets/b78778b9-2ab4-469a-b4d9-24bb36c9bac8)
7 | If there is no additional model vertex group for the base model vertex group (e.g., Man401 does not contain finger bones), create a new vertex group.<br>Actually, in this case, it is not necessary to name the vertex group.<br>In some cases, it is easier to work by creating an empty vertex group first, as shown in the figure. | ![gif29](https://github.com/user-attachments/assets/23811d94-0b08-41af-b056-9dc83074b60e)
8 | On the other hand, if there are multiple vertex groups for one vertex group in the base model, the multiple vertex groups need to be combined into one.The way this image is done, you will encounter weighting problems and the phenomenon of beams coming out of the body that will be introduced later(Part3), but there is a way to fix it, so we will continue with this. | ![pic11](https://github.com/user-attachments/assets/e166d985-f7cb-4d9e-8eaf-c56d8f06bc70)<br>![gif30](https://github.com/user-attachments/assets/3477e365-95fe-411f-aebf-7a55aebe6c70)
9 | The final step is to move the bones to fit the mesh of the additional model. | ![gif12](https://github.com/user-attachments/assets/48dc565d-3ec1-4eac-8cd7-769eb5ecbf8d)<br>![gif13](https://github.com/user-attachments/assets/1d895694-ec88-4201-b3ec-a4be57586beb)<br>![gif14-2](https://github.com/user-attachments/assets/fd4f39a6-586c-4e41-a8c1-d3a0fefa1f16)