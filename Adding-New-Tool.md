Adding a new tool to the TTool, one must concern about 2 modules of the TTool: 1) SLET (Object tracker) and 2) Tool head classifier.
1. 3D model of the object should be added so that the TTool has the access and use it for the tracker.
2. A new classifier must trained and added to the TTool so that the tool head detection could detect the new tool head [link](https://github.com/ibois-epfl/TTool/wiki/ML-Classifier).

# [1] Obtaining a 3D model from a physical tool
Obtain a 3D model from a physical tool could be complicated.
At IBOIS, we use 2 approaches depending on whether the model is so thin such as the saber saw blade or not.

## Approach #1: scanning from printer and do the manual extrusion on the blender / rhino
We can put the thin tool head on the scanner and acquire 2D image of the tool. Then we could extrude it to the correct thickness. Here is a tutorial how to do so [link](https://www.youtube.com/watch?v=shCZ2zjR5CU)

![2D Image scan](media/Adding-New-Drill-Bit---Toolhead/[1]circular_saw_scan.jpg)

By this approach, you should have. Please not that we name the final 3D object as "model" as a convention
1. model.obj - 3D model of the physical tool head.
2. model.mtl - complimentary file for the model.obj

## Approach #2: photogrammetry
The idea of photogrammetry is to secure images of the tool from different angels and reconstruct the 3D model from that. Hence, 2 crucial steps need to be done.
1. Acquiring the photos - at IBOIS, we use 2 different methods depending on the size of the physical objects.
   1.1 When the size is small enough we use the [foldio](https://orangemonkie.com/de/)
   1.2 When the size is too large to fit in the studio, we use the custom made stone scanner.
2. 3D reconstruction - we use the metashape program and the way we do it can be followed by this [link](https://github.com/ibois-epfl/aiac_synth_data/blob/master/docs/add_drill_bit.md)

![2D Image scan](media/Adding-New-Drill-Bit---Toolhead/[1]metashape-reconstruction.png)
By this approach, you should have. Please not that we name the final 3D object as "model" as a convention
1. model.obj - 3D model of the physical tool head.
2. model.mtl - complimentary file for the model.obj
3. model_occlusion.jpg - occlusion texture of the object from the 3D model reconstruction
4. model_normal.jpg - occlusion texture of the object from the 3D model reconstruction
5. model.jpg - diffuse map texture of the object from the 3D model reconstruction

# [2] Re-scale
Once the 3D model is obtained, we must re-scale it to the correct size. This can be done in the blender.
1. Use the measure tool to measure the reference part of the object and physical object. Here the diameter of the circle is measured, which is 1.5681m. 
![measure tool](media/Adding-New-Drill-Bit---Toolhead/[2]rescale-measure-large.png)]
2. Scale the 3D model to to same size as the physical tool head. The physical object is measured to be 0.020m. Hence, the scale factor is 0.020/1.5681 = 0.0127. To do this, press `s` and type in the scale factor. Then, press `enter`.
![rescaling the model using the scaling tool](media/Adding-New-Drill-Bit---Toolhead/[2]rescale-scale.png)
3. Check the scale by measuring the reference part of the object and physical object again. Here the diameter of the circle is measured, which is 0.020m.
![final scaled model which has 0.020m of diameter](media/Adding-New-Drill-Bit---Toolhead/[2]rescale-final.png)
By this step, you should have.
1. model.obj - 3D model that is re-scaled to the precise size of the physical tool head.
2. model.mtl - complimentary file for the model.obj

# [3] Adding metadata (ACIT)
Import the 3D model to the [reformatter util](https://github.com/ibois-epfl/TTool/tree/main/util). 
We use the circle mesh to do the reference points.
Depending on the 3D model, there are specific information points you need to add.
ACIT is the information to be parsed by Augmented Carpentry who uses them to derive all the essential information for fabrication process.
The tool types for the ACIT are defined as a data class in the AC project [here](https://github.com/ibois-epfl/augmented-carpentry/blob/main/src/AIAC/ACInfoToolhead.h).

Let's do the auger_drill_bit_20_235. The ACIT for "DrillBit" is defined in [here](https://github.com/ibois-epfl/augmented-carpentry/blob/c7748687f32cfd36dba3f54ec3434c64861d03d7/src/AIAC/ACInfoToolhead.h#L22). 
```cpp
        /// @brief name of the toolhead
        std::string NameACIT;
        /// @brief radius of the drillbit
        float RadiusACIT;

        /// @brief original position of the base of the toolhead
        glm::vec3 ToolbaseACIT;
        /// @brief original position of the tip of the toolhead
        glm::vec3 TooltipACIT;
        /// @brief original position of the tip of the toolhead eating the material
        glm::vec3 EattipACIT;
        /// @brief original position of the end of the drill chuck
        glm::vec3 ChucktipACIT;
```
This accords with the final ACIT metadata of the auger_drill_bit_20_235.
```xml
<acit version="0.1.0">
	<toolhead name="auger_drill_bit_20_235" type="drillbit">
		<toolbase> 0 0 0 </toolbase>
		<tooltip> 0 0 0.235 </tooltip>
		<eattip> 0 0 0.228 </eattip>
		<chucktip> 0 0 0.075 </chucktip>
		<radius> 0.02 </radius>
	</toolhead>
</acit>
```

To derive these information, we need `toolbase`, `tooltip`, `eattip`, `chucktip`, and `radius`.
1. Open the [reformatter util](https://github.com/ibois-epfl/TTool/tree/main/util).
2. Import the 3D model obj file to a new collection.
![import the model to the reformatter util](media/Adding-New-Drill-Bit---Toolhead/[3]1.add%20model)
3. `toolbase` should be at `<0, 0, 0>`. `tooltip` is the length of the tool head from the base which from factory is 235mm. With these two reference points, we can align our model with the tip at `<0, 0, 0.235>`. The references points are represented by the circle mesh [Layout > Object Model > Add > Mesh > Circle], or you can just copy it from the other existing collection.
![placing the first two reference points](media/Adding-New-Drill-Bit---Toolhead/[3]adding%20tip%20and%20base.png)
4. Adding the `eattip` and `chucktip`
![adding the eattip and chucktip](media/Adding-New-Drill-Bit---Toolhead/[3]chunk%20eat.png)
5. Export the mesh of the tool in the collection individually as a new obj file [Select the model, then File > Export > Wavefront (obj), select "selection only" and name it to `model`]. This will be the final 3D model of the tool head which has the corresponding ACIT information.
![export the individual mesh](media/Adding-New-Drill-Bit---Toolhead/[3]model%20export.png)
6. Create a new file named `metadata.acit` and copy the ACIT metadata to the file. Then, fill in the information you have derived in the "Object Property" > Transform > Location Z. Additionally, adding the `radius` of the tool head. This is the radius of the tool head. In this case, it is 0.02m.
7. Create another file name 'model.initpose' and give it initial pose of the model. Be careful of the indentation and the spacing. This will be used for automatic "config.yml" generation of the [python script](https://github.com/ibois-epfl/TTool/blob/main/util/load_dataset_2_config.py).

# [4] Putting everything together and publish it
Once everything is done, you should have
1. model.obj - 3D model that is re-scaled to the precise size of the physical tool head.
2. model.mtl - complimentary file for the model.obj
3. (optional) model_occlusion.jpg - occlusion texture of the object from the 3D model reconstruction
4. (optional) model_normal.jpg - occlusion texture of the object from the 3D model reconstruction
5. (optional) model.jpg - diffuse map texture of the object from the 3D model reconstruction
6. metadata.acit - xml formatted file with all the information crucial for the fabrication.
7. model.initpose - initial pose of the model. This will be used for automatic "config.yml" generation of the [python script](https://github.com/ibois-epfl/TTool/blob/main/util/load_dataset_2_config.py).

Put them to the file named by the tool head and zip it.
![screenshot of a zip file contain all the data](media/Adding-New-Drill-Bit---Toolhead/[4]putting.png)

Upload to [Zenodo](https://zenodo.org/). Specifically we have our dataset publicly available at [TTool-dataset](https://zenodo.org/record/8227732).

# [5] Update CMake TToolConfig
Update the Zenodo link in the [TTool's Config CMake Template](https://github.com/ibois-epfl/TTool/blob/a955639d46378ca363a06ea3d7354185c9713cbc/cmake/TToolConfig.cmake.in#L20) to the latest version, so that TTool has the most updated version of the dataset.

# [6] Congratulation
You have made it! You deserve a potato :)

![Potato](https://static.wikia.nocookie.net/minecraft_gamepedia/images/c/c1/Potato_JE3_BE2.png/revision/latest?cb=20190430222727)