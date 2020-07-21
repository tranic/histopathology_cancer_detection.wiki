Potential Candidates:
CNN, DenseNet, NasNet, ResNet, VGG, Inceptionv3, SEResNet, SEResNeXt

Parameters to evaluate:
- amount of input data (small size vs. full size. Which nets perform also good on small sizes?)
- conventional hyperparameters (lr, optimizer, lr_scheduler, epochs, ...)
- variations (resnet18 vs 34)
- pretrained vs. not-pretrained
- begründung welcher optimizer / lr scheduler + jeweilige policy
- Tiefe/Variation der Architekturen
- Initialisierung der Layer

Paper Research:
- Dense Net (from Jana) densenet121, densent169, desnet201
- ResNet (from Jana) resnet101, resnet152, Resnet34
- Inceptionv3
- Seresnet18, Seresnet34, Seresnet101
- Seresnext50, seresnext101
- VGG16

Some architecture cheat sheet for overview: https://docs.google.com/document/d/1iWhJiMT9pgWqYA_3-iRyvQ1DwlhV3hGdR-pinZiiHfk/edit

Systematic listing of all Kaggle architectures with performance that received equals or more than one upvote (sorted by descending public score)
| Architecture                                                          | Private Score | Public Score | Link                                                                                |
|-----------------------------------------------------------------------|---------------|--------------|-------------------------------------------------------------------------------------|
| CNN                                                                   | 0.9596        | 0.9754       | https://www.kaggle.com/vanshjatana/blending-power-0-9754                            |
| CNN                                                                   | 0.9673        | 0.9753       | https://www.kaggle.com/leeking/cnn-conv2d-separableconv2d-keras-new-model-1         |
| Densenet169                                                           | 0.9791        | 0.9744       | https://www.kaggle.com/jionie/tta-power-densenet169                                 |
| CbamResNet (CNN with Attention/ Convolutional Block Attention Module) | 0.9767        | 0.9738       | https://www.kaggle.com/seefun/you-really-need-attention-pytorch                     |
| Densenet201                                                           | 0.9553        | 0.9710       | https://www.kaggle.com/dromosys/fastai-v1-densenet201                               |
| NasNet Mobile (pretrained CNN)                                        | 0.9584        | 0.9709       | https://www.kaggle.com/CVxTz/cnn-starter-nasnet-mobile-0-9709-lb                    |
| ResNet50                                                              | 0.9585        | 0.9699       | https://www.kaggle.com/erikgaasedelen/vhl-starter-code                              |
| DenseNet121                                                           | 0.9616        | 0.9678       | https://www.kaggle.com/sdeagggg/densenet121-with-fast-ai-v1                         |
| VGG19                                                                 | 0.9576        | 0.9669       | https://www.kaggle.com/vishal22/histopathology                                      |
| ResNet50                                                              | 0.9426        | 0.9667       | https://www.kaggle.com/ingbiodanielh/cancer-detection-with-fastai-v2                |
| densenet169 (pretrained)                                              | 0.9628        | 0.9664       | https://www.kaggle.com/artgor/cancer-detection-with-kekas                           |
| DenseNet121                                                           | 0.9628        | 0.9656       | https://www.kaggle.com/rohitgr/fastaiv1-with-densenet121-and-focal-loss             |
| CNN                                                                   | 0.9598        | 0.9651       | https://www.kaggle.com/seefun/a-pytorch-pipeline-from-team-seed-323                 |
| DenseNet169                                                           | 0.9435        | 0.9639       | https://www.kaggle.com/guntherthepenguin/densenet169-with-wsi-split-and-focalloss   |
| ResNet50                                                              | 0.9469        | 0.9636       | https://www.kaggle.com/jtmurkz/keras-resnet50-0-96lb                                |
| DenseNet201                                                           | 0.9631        | 0.9625       | https://www.kaggle.com/sayantandas30011998/fastai-v1-densenet201                    |
| densenet169                                                           | 0.9505        | 0.9622       | https://www.kaggle.com/qitvision/a-complete-ml-pipeline-fast-ai                     |
| Densnet121                                                            | 0.9467        | 0.9621       | https://www.kaggle.com/suicaokhoailang/wip-densenet121-baseline-with-fastai         |
| DenseNet201                                                           | 0.9564        | 0.9607       | https://www.kaggle.com/dromosys/fastai-v1-densenet201-heatmap                       |
| Densenet169                                                           | 0.9708        | 0.9580       | https://www.kaggle.com/ashishpatel26/densenet-169-is-best-as-per-research-article   |
| CNN                                                                   | 0.9128        | 0.9579       | https://www.kaggle.com/soumya044/histopathologic-cancer-detection                   |
| CNN                                                                   | 0.9161        | 0.9563       | https://www.kaggle.com/bonhart/pytorch-cnn-from-scratch                             |
| CNN                                                                   | 0.9318        | 0.9562       | https://www.kaggle.com/abhinand05/histopathologic-cancer-detection-using-cnns       |
| NASNetMobile (pretrained CNN)                                         | 0.9506        | 0.9557       | https://www.kaggle.com/mpalermo/keras-pipeline-custom-generator-imgaug              |
| CNN                                                                   | 0.9102        | 0.9528       | https://www.kaggle.com/vbookshelf/cnn-how-to-use-160-000-images-without-crashing    |
| Densenet169                                                           | 0.9443        | 0.9522       | https://www.kaggle.com/guntherthepenguin/fastai-v1-densenet169                      |
| CNN                                                                   | 0.9300        | 0.9522       | https://www.kaggle.com/diskandar69/histopathologic-cancer-detection-with-fastai     |
| CNN                                                                   | 0.9255        | 0.9512       | https://www.kaggle.com/rhodiumbeng/histopathologic-cancer-detection-using-cnn       |
| CNN                                                                   | 0.8962        | 0.9496       | https://www.kaggle.com/phekima/covnet-review-beginner-lb-0-94                       |
| ResNet                                                                | 0.9145        | 0.9495       | https://www.kaggle.com/chanhu/residual-attention-network-pytorch                    |
| ResNet34                                                              | 0.9164        | 0.9483       | https://www.kaggle.com/userdxz/res34-with-pytorch                                   |
| VGG16                                                                 | 0.9447        | 0.9471       | https://www.kaggle.com/frlemarchand/transfer-learning-for-cancer-detection-keras    |
| NASNetMobile (pretrained CNN)                                         | 0.9239        | 0.9448       | https://www.kaggle.com/greg115/histopathologic-cancer-detector-lb-0-958             |
| ResNet50                                                              | 0.9243        | 0.9446       | https://www.kaggle.com/fadhli/starter-code-keras-resnet50-0-9275-lb                 |
| VGG19/VGG16                                                           | 0.9505        | 0.9442       | https://www.kaggle.com/vishal22/histo                                               |
| VGG19                                                                 | 0.9442        | 0.9393       | https://www.kaggle.com/twhitehurst3/cancer-detect-keras-92-acc                      |
| CNN                                                                   | 0.8342        | 0.9386       | https://www.kaggle.com/eiffelwong1/basic-cnn-for-cancer-detection-pytorch           |
| DenseNet121                                                           | 0.9119        | 0.9374       | https://www.kaggle.com/rpeer333/pytorch-densenet-for-cancer-detection               |
| DenseNet121                                                           | 0.8884        | 0.9362       | https://www.kaggle.com/msteger93/best-swagoverflowkernel-clr                        |
| NASNetMobile (pretrained CNN)                                         | 0.9504        | 0.9287       | https://www.kaggle.com/tunguz/cnn-starter-mobilenet2                                |
| MobileNet                                                             | 0.8960        | 0.9282       | https://www.kaggle.com/obischenko/nasnetmobile-fully-convolutional-network          |
| CNN                                                                   | 0.8914        | 0.9257       | https://www.kaggle.com/artgor/simple-eda-and-model-in-pytorch                       |
| CNN                                                                   | 0.9254        | 0.9113       | https://www.kaggle.com/gomezp/complete-beginner-s-guide-eda-keras-lb-0-93           |
| ResNet50                                                              | 0.9364        | 0.9100       | https://www.kaggle.com/vinlor/resnet-and-flow-from-dataframe-notebook               |
| ResNet101                                                             | 0.9003        | 0.9058       | https://www.kaggle.com/ashishpatel26/hc-detection-using-pytorch-resnet-101          |
| CNN                                                                   | 0.8976        | 0.9050       | https://www.kaggle.com/tjay4798/histopathologic-cancer-detection                    |
| CNN                                                                   | 0.8545        | 0.8963       | https://www.kaggle.com/hrmello/base-cnn-classification-from-scratch                 |
| CNN                                                                   | 0.8357        | 0.8796       | https://www.kaggle.com/fmarazzi/baseline-keras-cnn-roc-fast-10min-0-925-lb          |
| CNN                                                                   | 0.8168        | 0.8641       | https://www.kaggle.com/esuchards/keras-cancer-3                                     |
| CNN                                                                   | 0.8774        | 0.8615       | https://www.kaggle.com/wangze3/cancer-detection-with-deep-cnn                       |
| ResNet50                                                              | 0.8199        | 0.8594       | https://www.kaggle.com/gxkok21/resnet50-with-pytorch                                |
| CNN                                                                   | 0.7605        | 0.8104       | https://www.kaggle.com/abhijit96/histopathologic-cancer-detection                   |
| CNN                                                                   | 0.7062        | 0.7626       | https://www.kaggle.com/mrgraeme/histopathologic-keras-conv-v1                       |
| CNN                                                                   | 0.5559        | 0.6303       | https://www.kaggle.com/dmitrypukhov/cnn-with-imagedatagenerator-flow-from-dataframe |
| ResNet50                                                              | 0.5372        | 0.5471       | https://www.kaggle.com/winstonvan/python-keras-resnet50-for-cancer                  |
| CNN                                                                   | 0.5000        | 0.5000       | https://www.kaggle.com/maxlenormand/my-very-first-cnn                               |
| ResNet50                                                              | 0.4813        | 0.3753       | https://www.kaggle.com/rohitgadhwar/histopathologic-cancer-detection-notebook       |