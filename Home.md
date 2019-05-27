Welcome to the Udacity_DL_Dog_Classifier wiki!

[//]: # (Image References)

[image1]: ./images/sample_dog_output.png "Sample Output"
[image2]: ./images/vgg16_model.png "VGG-16 Model Layers"
[image3]: ./images/vgg16_model_draw.png "VGG16 Model Figure"


## Description

This project involved two major components. The first component is indentifying if the input image includes a dog or human. To detect human faces, I used OpenCV's [Haar feature-based cascade classifiers](https://docs.opencv.org/trunk/d7/d8b/tutorial_py_face_detection.html). To detect if the input image is a dog, I fed the input into a VGG-16 pretrained classfier. The pre-trained VGG-16 classifier has 1000 total labels and the labels for dogs is any label between 151 - 268 (inclusive). The second component is essentially the CNN models used to predict the canine breed of the input image. For this task I created a CNN architecture from scratch and used a pre-trained VGG-16 model (see Architecture page). Finally to combine both of these component's, I created a simple dog application that takes the user's input image(s) and predict's if it's a dog or human and its most likely canine breed (even if it's a human!).


![Sample Output][image1]