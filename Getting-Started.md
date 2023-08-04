There are two types of TTool usage: TTool as an API and as a standalone program.

## TTool API - where to start using / developing
In order to use this project as an API or start developing from this project, please start from [ttool.h](./include/ttool.hh). This is the header of the class `ttool` from which you can make a call to all the APIs.

In order to see how [ttool.h](./include/ttool.hh) is being used, we created a standalone program for this project. This executable file is [main.cc](./src/main.cc). It is a good demonstration of how `ttool` is being used a called.

Essentially, this is how ttool is used in the main. Other parts of the `main.cc` are just the object for ttool standalone program.
```cpp
#include "ttool.hh"

...

// ttool setup with `std::string` pathToTToolRootDir, `std::string` configFilePath and `std::string` calibFilePath
std::shared_ptr<ttool::TTool> ttool = std::make_shared<ttool::TTool>(pathToTToolRootDir, configFilePath, calibFilePath);

// detect tool head model
std::string label = ttool->Classify(image);

// change the object according to the label
int modelID = ttool->GetModelManager()->GetObjectID(label);
if (modelID != -1)
    ttool->GetModelManager()->SetObjectID(modelID);

// changing the model to be tracked, adjusting the 6DoF pose of the model via `char` key.
ttool->ManipulateModel(key);

// Estimate the pose from `cv::Mat` image
ttool->RunOnAFrame(image);

// Getting the estimated pose
cv::Matx44f pose = ttool->GetPose();
```
## Standalone TTool
Now that the `ttool` runs alone, there might be no GLFW initialization/OpenGL context that the SLET tracking can run. Thus, in the `main.cc`, it calls intailization and termination before and after using `ttool` or using any OpenGL. 

🚧 **THIS APPLIES TO EVERTHING RELATED TO OPENGL, INCLUDING the ttool::standaloneUtils::Visualizer** 🚧

```cpp
#include "util.hh"

...

// Before intializing and using `ttool`
// Intiailizing GLFW
auto GLFWWindow = ttool::standaloneUtils::InitializeStandalone();

... // Using `ttool`, or anything related to OpenGL

// After finished using `ttool`
// Terminate GLFW
ttool::standaloneUtils::TerminateStandalone(GLFWWindow);
```

Consequently, we can see the `main.cc` of the standalone program be the following
```cpp
#include "ttool.hh"
#include "util.hh"

// Before intializing and using `ttool`
// Intiailizing GLFW
auto GLFWWindow = ttool::standaloneUtils::InitializeStandalone();

//======== BEGIN Using `ttool`, or anything related to OpenGL ========//
// ttool setup with `std::string` pathToTToolRootDir, `std::string` configFilePath and `std::string` calibFilePath
std::shared_ptr<ttool::TTool> ttool = std::make_shared<ttool::TTool>(pathToTToolRootDir, configFilePath, calibFilePath);

// detect tool head model
std::string label = ttool->Classify(image);

// change the object according to the label
int modelID = ttool->GetModelManager()->GetObjectID(label);
if (modelID != -1)
    ttool->GetModelManager()->SetObjectID(modelID);

// changing the model to be tracked, adjusting the 6DoF pose of the model via `char` key.
ttool->ManipulateModel(key);

// Estimate the pose from `cv::Mat` image
ttool->RunOnAFrame(image);

// Getting the estimated pose
cv::Matx44f pose = ttool->GetPose();
//======== END Using `ttool`, or anything related to OpenGL ========//

// After finished using `ttool`
// Terminate GLFW
ttool::standaloneUtils::TerminateStandalone(GLFWWindow);
```

There are other `ttool::standaloneUtils` that might be useful, but not vital for TTool API. This includes `ttool::standaloneUtils::Camera` and `ttool::standaloneUtils::Visualizer`.

`ttool::standaloneUtils::Camera` was modified from SLET for managing the camera and undistort the frame with the calibration file.

`ttool::standaloneUtils::Visualizer` was modified the user interface of the standalone program that shows all the keymap help, useful information and most importantly, visualize the 3D model to see the tracker.

How to initialize and use them can also be seen in the `main.cc`.