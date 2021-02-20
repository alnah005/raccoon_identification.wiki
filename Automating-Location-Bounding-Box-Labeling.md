# Automating Location Bounding Box Labeling

Using the ideas from [this paper](https://besjournals.onlinelibrary.wiley.com/doi/abs/10.1111/2041-210X.13504?casa_token=l-GmuX5QYAsAAAAA:GR-cdix0EWAc0MqYSQiJvWUQdBOVTBOjGb0luYjKv5FUGBNN9ty82Pxr7gZlPjcYiwyK9C0azx0IwPU), we want to first investigate if it is possible to identify the locations of objects using only Microsoft's Mega Detector (Faster RCNN). 

Here's a summary of available resources:

* 27294 bounding box and classification labeled frames (human, skunk, cat, other, raccoon, fox)
* Microsoft Mega Detector that predicts bounding boxes and classifies them into (animal, human, vehicle)

Using the resources above, we began the analysis with the following:

1. Used the Mega Detector to obtain the predictions for the 27294 frames and stored them [here](https://github.com/alnah005/raccoon_identification/blob/main/Automating_Location_Bounding_Box_Labeling/raccoon_mega_detector_labels.json)
2. Using the volunteer labels [here](https://github.com/alnah005/raccoon_identification/blob/main/Automating_Location_Bounding_Box_Labeling/raccoon_volunteer_labels.json) and the mega detector predictions, we ran [box_compare.py](https://github.com/alnah005/raccoon_identification/blob/main/Automating_Location_Bounding_Box_Labeling/box_compare.py) to obtain the results for two experiments ([1](https://github.com/alnah005/raccoon_identification/tree/main/Results/expirement1) and [2](https://github.com/alnah005/raccoon_identification/tree/main/Results/expirement2))