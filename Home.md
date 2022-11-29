Project 3 - Group 1  
Name:  Wenjin Su, Kevin Wei, Ferdz Duterte  
Email:  
                [wsu5@horizon.csueastbay.edu](mailto:wsu5@horizon.csueastbay.edu)  
		[kevin.wei@csueastbay.edu](mailto:kevin.wei@csueastbay.edu)  
		[fduterte@horizon.csueastbay.edu](mailto:fduterte@horizon.csueastbay.edu)   
 
# Section 1 Execution Instructions:  
  
![screenshot4](https://user-images.githubusercontent.com/32559066/204461179-1d889cc8-668d-4711-a8ae-3b99881b884c.png)  

**Screenshot 1.1 = screen shot of your files uploaded to Project 1 turn in folder on blackboard**

Download source code from Canvas
  or go to Github repository `https://github.com/kevinawei/Stroke_Detection_App`  

Open Android Studio. From the Welcome screen, select Open an existing Android Studio project.  

From the Open File or Project window that appears, navigate to and select the tensorflow-lite/examples/object_detection/android directory. Click OK.  

If it asks you to do a Gradle Sync, click OK.  

With your Android device connected to your computer and developer mode enabled, click on the green Run arrow in Android Studio.  

![screenshot10](https://user-images.githubusercontent.com/32559066/204462822-382c536d-b69c-4889-8c18-5839645a18bb.png)   
**screenshot 1.2 = directory view of "temp" directory you unzipped file to showing the unziped files and directory structures.**  

![screenshot6](https://user-images.githubusercontent.com/32559066/204462055-1a4a37d0-9dea-44e5-913e-579dcdc3129f.png)  
**screenshot 1.3 = Eclipse running where you have opened up project file in "temp" directory.**  

![screenshot7](https://user-images.githubusercontent.com/32559066/204462270-6a6c62ae-513f-41b4-b503-5e2c30de6623.png)  
**screenshot 1.4 = Eclipse running the application - show screenshot of it running. If I must do something beyond simply hitting the "run" button, you need to give screenshots and step by step instructions.**  

**Execution Instruction:** Create/Select a virtual device from device manager. Make sure to enable the front and back cameras for the application.  
Go to Edit for the selected device  
Show advanced settings  
Set Camera Front to Webcam0 and Camera Back to Webcam0  
Simply run the application with the above device configuration   

# Section 2 Code Description
The application code is mostly repurposed from an existing tflite object detection demo which can be found here: https://www.tensorflow.org/lite/examples/object_detection/overview  

Small adjustments were made to accommodate our model such as changing the UI and removing other included models which were automatically downloaded on build.  

# Section 3 Testing:
section 3.1: starting application  
![screenshot8](https://user-images.githubusercontent.com/32559066/204580493-c669eaaf-c8b5-4f3c-af9a-7f27be8bd63a.png)  
**screenshot 3.1a= showing icon and resulting starting GUI.**  

![screenshot9](https://user-images.githubusercontent.com/32559066/204580733-62ac6075-ece7-4081-95e9-34bc5214b3e7.png)  
**screenshot 3.1b= the image being viewed in your application that was just loaded.**  

section 3.2: use-step 1    you need to discuss your results….discuss the steps involved in using the Android application including how the image or images are taken using the Android camera and the results.  

![Picture7](https://user-images.githubusercontent.com/32559066/204581644-0e1220d6-e6d1-439b-822b-1ac51ea145d9.png)  
![Picture8](https://user-images.githubusercontent.com/32559066/204581672-413c78a7-f226-4c2f-92d9-e991a2bce5c3.png)  


From testing the app on various stroke patient images, the results are fairly accurate. The model has a difficult time ever detecting any abnormalities in patients’ jaws, but this was to be expected as there were not many examples in our training data that included extremely asymmetrical jaw shape. The model also had a difficult time sometimes with detecting StrokeEyes in patients wearing glasses, although sometimes it seemed to be fine (this could be another issue with the variety of the training data provided). Overall the model was very good at detecting eyes and mouth as separate and rarely had any cases with misplaced bounding boxes. There are however many false positives and the model will detect normal looking eyes and mouth as StrokeEyes and Mouth occasionally.  

# Section 5 Youtube Link:
https://www.youtube.com/watch?v=cFTPK8GRpsU  







