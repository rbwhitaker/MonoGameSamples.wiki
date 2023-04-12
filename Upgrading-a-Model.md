When porting a project to MonoGame, you'll run into content that cannot be imported by MonoGame.
In particular, I have yet to see an FBX model that worked.

Before you get started, you may want to see if the model in use has already been converted.
In particular, there is a tank model and a "dude" model that both are complex, with lots of parts, textures, and in the dude model case, bones and animations as well.
Rather than fighting through a process to do the conversion, see if you can just use a previously converted one instead.

Here's the process that I've used to make them work, though some fine tuning may be necessary.

## Use the FBX Converter Tool

Grab this tool from Autodesk and import the file: https://www.autodesk.com/developer-network/platform-technologies/fbx-converter-archives.

There is some trickiness around getting the textures and everything right.
I'm not 100% sure I've got this process figured out, so if anybody else wants to confirm (or I can later), I'd love to hear if this works.

1. Give the file you want to convert a new name, like model-old.fbx, but keep it and all the textures right there.
2. Ensure the directory for the destination files is the same location.
3. Rename the selected file to what you want it to be (model.fbx).
4. Run **Convert** to complete the conversion.

## Import and Export with Blender

Having a Blend file for models used repeatedly is never going to be a bad step, but more importantly, some of these FBX models seem scaled weird when coming from the FBX Converter tool.
Running the model through Blender seems to fix this.
(It's possible this step is completely unnecessary, but I've repeatedly had to deal with scaling issues. You may or may not encounter similar problems.)

1. Open Blender with a clean workspace.
2. Delete the camera, default cube, and light.
3. Import the FBX file.
4. Export the project as an FBX file.
5. Save the project in a .blend file for future reference.

## Models with Bones

In models with bones, there is a chance of getting this error:

> Skeleton has 75 bones, but the maximum supported is 72.

The maximum supported will remain the same, but the specific count depends on the model.

Blender adds "leaf" bones to things when doing an FBX export. This adds more bones than you see in Blender, and is a potential problem here.

When exporting models with bones, in the settings under **Armature**, uncheck the **Add Leaf Bones** checkbox to get around this issue.
