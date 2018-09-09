# STILL UNDER CONSTRUCTION

This tutorial assume that you have knowledge of creating models in milkshape.

so we start by opening up milkshape and loading your model.
Now there are a few limits to md3 that you should know about:

MD3 Limits

The MD3 file format has several limits that you should consider when making a model for this format. These are outlined below. If your model has more that the MD3 limit, the file will not be saved correctly and you should get a error message.

    Only faces and verticies in a group get saved.
    The MD3_PATH+file name cannot be longer than 63 characters.  (Textures and model names)
    The group name and point name cannot be longer than 63 characters.
    Maximum of 1024 animation frames
    Maximum of 16 Points (Quake 3 Tags)
    Maximum of 32 Groups
    Maximum of 256 Textures per Group
    Maximum of 8192 Triangles per Group
    Maximum of 4096 Verticies per Group

but luckily in Milkshape we have the group function and as you see we can have some.

I've made an lamp model here wich I will put in game:

![](https://github.com/thewolfteam/Mapping_Tutorials/blob/master/milkshapetogame/tut1.png)

so the first thing we need todo is to create a .qc file.
If you wonder what that is, qc stands for quake control .
this file controls what image goes to what part and paths to where these is.
also path to where model should be.
so then we do this:
![](https://github.com/thewolfteam/Mapping_Tutorials/blob/master/milkshapetogame/tut2.png)