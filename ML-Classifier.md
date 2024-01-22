# Classifier
TTool has a embedded ML to classify the tool head which will automatically change the 3D model accordingly. The classifier is trained and exported in [Torch script](https://pytorch.org/docs/master/jit.html) format.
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
where,

- `[-n]`: the number of classes
- `[-c]`: the path to the model checkpoint
- `[-o]`: the output path of the model in `torchscript` format


3. Done! The model is exported to the torchscripts folder. The config.yml is pointing to this folder with the model name `efficientnet.pt`. Now, TTtool will load this model when it is launched.

## Changing the classifier architecture
To change the architecture, there are few things to keep in mind
1. `model_export.py` will need to load the checkpoint with the right architecture. Thus, please import your implemented model class and load them accordingly. The conversion to `torchscript` should remain the same
2. `ttool::ML::Classifier::Transform` should be changed with respect to what the new architecture expects. This is very crucial, otherwise, you could experience a drastic performance drop from the Python version to the C++ version. For example, we implemented your `Transform` for EffiecientNetV2 classifier according to [PyTorch's python implementation](https://pytorch.org/vision/stable/models/generated/torchvision.models.efficientnet_v2_s.html)

## ML Model from TTool‐AI

You've now received the model and labels from the [TTool-AI](https://github.com/ibois-epfl/TTool-ai):

![image](https://github.com/ibois-epfl/TTool-ai/assets/74295705/eeb9ab03-fe95-4be4-86a2-d5cf7e867bc2)

After downloading these files, place them into the following directory:[ai/torchscripts](https://github.com/ibois-epfl/TTool/tree/main/ai/torchscripts)

Your folder structure should look like this:

```
ai/
├── torchscripts
    ├── efficientnet.pt
    ├── labels.txt

```
Once you've done this, it's time to rebuild the system. The [classifier.cmake](https://github.com/ibois-epfl/TTool/blob/main/cmake/classifier.cmake) will take the labels from [labels.txt](https://github.com/ibois-epfl/TTool/blob/main/ai/torchscripts/labels.txt) and place them into [assets/config.yml](https://github.com/ibois-epfl/TTool/blob/main/assets/config.yml). After rebuilding, make sure to check that the labels in `labels.txt` and `config.yml` are the same for consistency.

Done! Now, TTool will load this model when it is launched.

## TTool‐AI dataset folders: 

The data for TTool-AI, including uploaded videos, video datasets, as well as weights and labels, is stored in the following directory: `DATA_DIR=/media/18TB_ibois_stock/data`.

The Postgres database, which holds comprehensive details about the datasets, videos, and their associated weights and labels, is backed up at this location: `POSTGRES_DIR=/media/18TB_ibois_stock/postgres/data`.
