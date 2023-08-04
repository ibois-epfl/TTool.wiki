# Classifier
TTool has a embedded ML to classifies the tool head which will automatically change the 3D model accordingly. The classifier is trained and exported in [Torch script](https://pytorch.org/docs/master/jit.html) format.
All the source code for training the classifier, as well as exporting it, is in the [ai folder](https://github.com/ibois-epfl/TTool/tree/main/ai).

## Exporting the model to TTool
We follow the steps from official [Torch tutorial](https://pytorch.org/tutorials/advanced/cpp_export.html). The following script only support the architecture EfficientNetV2, so does the TTool.

1. put the model checkpoint to the [ai/checkpoints](https://github.com/ibois-epfl/TTool/tree/main/ai/checkpoints)
```
ai/
├── checkpoints
    ├── epoch=45-step=28934.ckpt
```
2. run the export script, we recommend to export the model to the torchscript folder as the config.yml is pointing to this folder.
```
python model_export.py -n 9 -c checkpoints/epoch=41-step=8064.ckpt -o torchscripts/efficientnet.pt
```
For the arguments, `-n` is the number of classes, `-c` is the checkpoint path, `-o` is the output path.
3. Done! The model is exported to the torchscripts folder. The config.yml is pointing to this folder with the model name `efficientnet.pt`. Now, TTtool will load this model when it is launched.

## Changing the classifier architecture
To change the architecture, there are few things to keep in mind
1. model_export.py will need to load the checkpoint with the right architecture. The conversion to torchscript should remain the same
2. `ttool::ML::Classifier::Transform` should be changed with respect to what the new architecture expects. This is very crucial, otherwise, you could experience a drastic performance drop from the Python version to the C++ version.