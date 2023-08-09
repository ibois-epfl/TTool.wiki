Adding a new drill bit to the TTool, one must concern about 2 modules of the TTool: 1) SLET (Object tracker) and 2) Tool head classifier.
1. 3D model of the object should be added so that the TTool has the access and use it for the tracker.
2. A new classifier must trained and added to the TTool so that the tool head detection could detect the new tool head [link](https://github.com/ibois-epfl/TTool/wiki/ML-Classifier).

# [1] Obtaining a 3D model from a physical drill bit
Obtain a 3D model from a physical drill bit could be complicated.
At IBOIS, we use 2 approaches whether the model is so thin such as the saber saw blade or not.

## Approach #1: scanning from printer and do the manual extrusion on the blender / rhino
We can put the thin tool head on the scanner and acquire 2D image of the tool. Then we could extrude it to the correct thickness. Here is a tutorial how to do so [link](https://www.youtube.com/watch?v=shCZ2zjR5CU)

By this approach, you should have. Please not that we name the final 3D object as "model" as a convention
1. model.obj - 3D model of the physical tool head.
2. model.mtl - complimentary file for the model.obj

## Approach #2: photogrammetry
The idea of photogrammetry is to secure images of the tool from different angels and reconstruct the 3D model from that. Hence, 2 crucial steps need to be done.
1. Acquiring the photos - at IBOIS, we use 2 different methods depending on the size of the physical objects.
   1.1 When the size is small enough we use the [foldio](https://orangemonkie.com/de/)
   1.2 When the size is too large to fit in the studio, we use the custom made stone scanner.
2. 3D reconstruction - we use the metashape program and the way we do it can be followed by this [link](https://github.com/ibois-epfl/aiac_synth_data/blob/master/docs/add_drill_bit.md)

By this approach, you should have. Please not that we name the final 3D object as "model" as a convention
1. model.obj - 3D model of the physical tool head.
2. model.mtl - complimentary file for the model.obj
3. model_occlusion.jpg - occlusion texture of the object from the 3D model reconstruction
4. model_normal.jpg - occlusion texture of the object from the 3D model reconstruction
5. model.jpg - diffuse map texture of the object from the 3D model reconstruction

# [2] Re-scale
Once the 3D model is obtained, we must re-scale it to the correct size. This can be done in the blender.
1. Use the measure tool to measure the reference part of the object and physical object.
2. Scale the 3D model to to same size as the physical tool head.

By this step, you should have.
1. model.obj - 3D model that is re-scaled to the precise size of the physical tool head.
2. model.mtl - complimentary file for the model.obj

# [3] Adding metadata (ACIT)
Import the 3D model to the [reformatter util](https://github.com/ibois-epfl/TTool/tree/main/util). 
We use the circle mesh to do the reference points.
Depending on the 3D model, there are specific information points you need to add.
ACIT is the information to be parsed by Augmented Carpentry who uses them to derive all the essential information for fabrication process.
The tool types for the ACIT are defined as a data class in the AC project [here](https://github.com/ibois-epfl/augmented-carpentry/blob/main/src/AIAC/ACInfoToolhead.h).

Let's do the auger_drill_bit_20_235

# [4] Putting everything together and publish it
Once everything is done, you should have
1. model.obj - 3D model that is re-scaled to the precise size of the physical tool head.
2. model.mtl - complimentary file for the model.obj
3. (optional) model_occlusion.jpg - occlusion texture of the object from the 3D model reconstruction
4. (optional) model_normal.jpg - occlusion texture of the object from the 3D model reconstruction
5. (optional) model.jpg - diffuse map texture of the object from the 3D model reconstruction
6. metadata.acit - xml formatted file with all the information crucial for the fabrication.
7. model.initpose - initial pose of the model. However, as of writing now, this pose of acit will be replaced by the initial pose defined in the config.yml of the TTool anyway.

Put them to the file named by the tool head and zip it.
Upload to [Zenodo](https://zenodo.org/). Specifically we have our dataset publicly available at [TTool-dataset](https://zenodo.org/record/8227732).

# [5] Update CMakeList for automatic downloading
Update the Zenodo link in the [TTool's Config CMake Template](https://github.com/ibois-epfl/TTool/blob/a955639d46378ca363a06ea3d7354185c9713cbc/cmake/TToolConfig.cmake.in#L20) to the latest version, so that TTool has the most updated version of the dataset.

# [6] Congratulation
You have made it! You deserve a potato :)

![Potato](https://static.wikia.nocookie.net/minecraft_gamepedia/images/c/c1/Potato_JE3_BE2.png/revision/latest?cb=20190430222727)