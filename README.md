# Saguaro Computer Vision Model
In this project, labeled saguaro images were used to train a computer vision model to detect buds and stems in images of saguaros. Various YOLO models were tested, changing epochs, image size, and pretrained models, to create the most accurate model possible. 
## Data Collection
The labeled images came from a [past project](https://github.com/Ihaberkorn/Saguaro-Data-Analysis) where 300 saguaro images were collected from the month of May between the years 2016 and 2026 to see if there was a significant difference between the amount of buds per stem each year. In this project, boxes were drawn around the buds and stems in each image then saved in the YOLO format. Here is an example of what a labeled saguaro looks like in this software:

<p align="center">
  <img width="307" height="432" alt="image" src="https://github.com/user-attachments/assets/8717f07c-f0cf-43af-9cb5-275923f9ab26" /><br>
  <em>Good example of image labeling. Large boxes are stems, small dots are buds.</em>
</p>
<br>

The data from this project had to be altered slightly to better suit the YOLO training software. First, the sets of images and labels had to be randomly split to 70% train, 15% val, and 15% test folders which was done [with python](reorganizing_images.ipynb). Then the class numbers in the YOLO label files had to be changed so the training software could read it better, this was also done [through python](Fix_Classes.ipynb).
## Model Training
After the data was properly formatted, various models were trained until the best performing one was found. This process can be seen in [Model_Training.ipynb](Model_Training.ipynb). Here is the inputs and outputs of each one:

<p align="center">
  <img alt="image" src="static/screenshot.jpg" /><br>
  <em>Flow of models used</em>
</p>
<br>

The first model was simple, using the yolo26n.pt pretrained model, 50 epochs, and an image size of 640. It had okay results, missing most far away buds and some stems. Each of the following models built off of this one, testing higher epochs, image sizes, and eventually a larger pretrained model. The best model had 100 epochs, an image size of 832, and used the yolo26n.pt. While the results were not a significant amount better than the original model, it was the best that could be done with the time allotted. Here are some of the results this model had:

<p align="center">
  <img src="static/model_results.jpg" /><br>
  <em>Some results from the best model</em>
</p>
<br>

Overall, it seems to do fairly well, detecting most of the stems and buds in each image. However, it seems to miss up close stems and some far away buds. The best performing run of the model was then ran on all of the saguaro images and the amount of buds and stems per image was collected. 
## Model Comparison
With this information, the predicted bud counts were compared against the actual counts. The predicted buds had a mean difference of 3.2 while the predicted stems had a mean difference of 1.4. The mean buds per stem per image per year for actual and predicted was then graphed side by side:

<p align="center">
  <img src="static/comparison.png" /><br>
  <em>Actual bud per stem per image per year vs predicted</em>
</p>
<br>

Overall, the predicted seems to be close to the actual with some years being more off than others. The predicted data was then compared against the statistical tests done on the actual data. The numbers were slightly different in the tests testing if an anova is valid as well as in the Kruskal Wallis test, but they still yielded the same results. However, when doing a pairwise comparison, there was 3 more pairs of years with significant differences than in the actual data. Outliers were then removed from the data to see if that would make a difference in the comparison. Each of the tests had similar results, but this time the pairwise comparison test only had one more significantly different year than in the actual. This can all be seen in [Compare_actual_vs_predicted.ipynb](Compare_actual_vs_predicted.ipynb).

So, overall this model is not perfect and could be improved but it still yields very similar results to the actual counts of buds per stem per image per year. In its current state, it could be used to do most of the work but someone would have to go through and check each of the images. 