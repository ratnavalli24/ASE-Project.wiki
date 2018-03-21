**PROJECT TITLE : THE ROVER** 

Module : Travel and Tourism 

**PROJECT TEAM : 8**

MEMBER 1 : AVASARALA, RATNAVALLI (2)

MEMBER 2 : THOUTULA, SINDHUJA (43)

MEMBER 3 : JYOSHI, HARISH CHANDRA (9)

MEMBER 4 : KOLLA, SAI NAGARJUNA (12)

**1.Introduction:**

**2. Project Goal and Objectives:**

**2.1 Motivation:**

To provide the travel assistance to travellers in planning the tour, acquiring accommodation and the transportation facilities and also to overcome the difficulties faced by them like the language barrier and the restaurant/food availabilities, search for the tourist attractions has motivated us to develop an app with all the requirements integrated with augmented Reality, which would help them to give a best travel experience.

**2.2 Significance/uniqueness:**
 
This system has all the travel support and guidance options with augmented reality feature integrated in a single platform.

**2.3 Objective:**

Our idea is to develop a web application for a particular tourist attraction and implement augmented reality on it for a better tourist experience by integrating various facilities on a single platform.

**2.4  System Features:** 

•The user can login using any social networking sites like google or facebook or create an account and get assistance about the places he is planning to have a tour.

•Using Augmented Reality get the instant Text Translation of any text to their native languages.

•Acquire the shortest distance suggestions, Transportation facilities available, estimated time of reaching and the nearby restaurants and the accommodations along their way to destination.

•Gets to know the historical and the cultural information of a monument or a place and also how would they appear in a different season or in the past years.

•Travellers will never get bored during their long drives by playing  educational games about their destinations.

•Obtain the weather Forecast even before reaching the destination in an interactive way with augmented reality feature.

**3. First Increment Report:**

**3.1 REST Services:**

Google Maps API

OpenWeatherMap API.

Knowledge Graph Search API

**3.2 Detailed Design of Features**

**Wireframes:**

![](https://github.com/ratnavalli24/ASE-Project/blob/master/Increment%202/Documentation/1.PNG)

![](https://github.com/ratnavalli24/ASE-Project/blob/master/Increment%202/Documentation/2.PNG)

![](https://github.com/ratnavalli24/ASE-Project/blob/master/Increment%202/Documentation/3.PNG)

**Architecture Diagram:**

![](https://github.com/ratnavalli24/ASE-Project/blob/master/Increment%202/Documentation/4.PNG)

**Sequence Diagram:**

**Sequence diagram of User Register and Login**

![](https://github.com/ratnavalli24/ASE-Project/blob/master/Increment%202/Documentation/5.PNG)
 
**Class Diagram:**

![](https://github.com/ratnavalli24/ASE-Project/blob/master/Increment%202/Documentation/6.PNG)

**3.3 Testing:**

![](https://github.com/ratnavalli24/ASE-Project/blob/master/Increment%202/Documentation/7.PNG)

**3.4 Implementations:**

Screenshots of the Web application:

![](https://github.com/ratnavalli24/ASE-Project/blob/master/Increment%202/Documentation/8.PNG)

![](https://github.com/ratnavalli24/ASE-Project/blob/master/Increment%202/Documentation/9.PNG)

![](https://github.com/ratnavalli24/ASE-Project/blob/master/Increment%202/Documentation/10.PNG)

 **3.5 Deployment** 

Screenshots of the app deployed into Android Emulator

![](https://github.com/ratnavalli24/ASE-Project/blob/master/Increment%202/Documentation/11.PNG)

![](https://github.com/ratnavalli24/ASE-Project/blob/master/Increment%202/Documentation/12.PNG)

![](https://github.com/ratnavalli24/ASE-Project/blob/master/Increment%202/Documentation/13.PNG)

![](https://github.com/ratnavalli24/ASE-Project/blob/master/Increment%202/Documentation/14.PNG)

**3.6 Project Management:**

Following are the screenshots of the Issues and Burndown chart in ZENHUB

![](https://github.com/ratnavalli24/ASE-Project/blob/master/Increment%202/Documentation/15.PNG)

![](https://github.com/ratnavalli24/ASE-Project/blob/master/Increment%202/Documentation/16.PNG)

![](https://github.com/ratnavalli24/ASE-Project/blob/master/Increment%202/Documentation/17.PNG)
  
Work to be Done in ZenHub:

![](https://github.com/ratnavalli24/ASE-Project/blob/master/Increment%202/Documentation/18.PNG)

![](https://github.com/ratnavalli24/ASE-Project/blob/master/Increment%202/Documentation/19.PNG)
  
**3.7 Bibilography:**

https://stackoverflow.com/questions/5806220/how-to-connect-to-my-http-localhost-web-server-from-android-emulator-in-eclips

https://www.creative-tim.com/bootstrap-theme Increment report

**Second Increment Report**

**Existing Services/REST API**

In this increment we made use of the following APIs:

1)The Google Maps GeoLocation API:

A successful geolocation request will return a JSON-formatted response defining a location and radius.

Location: The user’s estimated latitude and longitude, in degrees. Contains one latitude and one longitude subfield.

Accuracy: The accuracy of the estimated location, in meters. This represents the radius of a circle around the given location.

2)OpenWeatherMap API:

It is used to predict the weather in a particular place, depending on which one can plan a tour. 

3)UClassify Sentiment Analysis API:

UClassify API is a machine learning web service API used to create and share the classifiers, i.e for the free text classification.

4)Translate YANDEX API:

This API supports more than 90 languages and can translate separate words or complete texts. We used this API to translate in a mobile app or web service for end users.

5)Clarifai Visual Recognition API:

This API has got the Camera feature in it through which it is possible to capture things and know the particulars about it which would be a great comfort to a travel person during his travel time. 

**Detail Design of Features (using tools)**

**Wireframes:**

**Login Wireframe:**

Login Activity Performed:

![](https://github.com/ratnavalli24/ASE-Project/blob/master/Increment%202/Documentation/Login%20Wireframe.PNG)

**Wireframe of the Page using APIs:**

![](https://github.com/ratnavalli24/ASE-Project/blob/master/Increment%202/Documentation/Wireframe%202.PNG)

**Architecture Diagram:**

![](https://github.com/ratnavalli24/ASE-Project/blob/master/Increment%202/Documentation/Architecture%20diagram.PNG)

**Sequence Diagram:**

![](https://github.com/ratnavalli24/ASE-Project/blob/master/Increment%202/Documentation/Sequence%20Diagram.PNG)

**Sequence diagram of User Register and Login**

![](https://github.com/ratnavalli24/ASE-Project/blob/master/Increment%202/Documentation/Sequence%20Diagram%202.PNG)

**Class Diagram:**

![](https://github.com/ratnavalli24/ASE-Project/blob/master/Increment%202/Documentation/Class%20Diagram.PNG)

**Testing**

The unit tests are performed using karma and jasmine plugins in webstorm.

1.We have written 3 unit test cases for the login page using karma and jasmine framework.

2.Navigate to the Ionic project and go to the node_modules folder.

3.Install the karma and jasmine modules.

4.Now create karma.conf JS file using.

5.Add the files of source and test cases into the karma config file.

6.Now create three test cases in angular js file.

7.We have created test cases for username and password to check if the username is empty, password is empty and both username , password is empty.

8.Test cases are executed through the karma.conf.js file and results are executed in the console

**Unit testing**

![](https://github.com/ratnavalli24/ASE-Project/blob/master/Increment%202/Documentation/Test%20cases.PNG)

![](https://github.com/ratnavalli24/ASE-Project/blob/master/Increment%202/Documentation/Karma.config)

![](https://github.com/ratnavalli24/ASE-Project/blob/master/Increment%202/Documentation/Test%20Cases.js%20Page.PNG)

![](https://github.com/ratnavalli24/ASE-Project/blob/master/Increment%202/Documentation/Execution%20of%20Test%20Case.PNG)

**Performance Testing**:

1.Installed the YSlow extension for chrome browser and started the application.

2.We can see the results, grades and statistics of the application from the Yslow.

Graded C in Login Page:

![](https://github.com/ratnavalli24/ASE-Project/blob/master/Increment%202/Documentation/a.PNG)

Login Page Statistical Report:

![](https://github.com/ratnavalli24/ASE-Project/blob/master/Increment%202/Documentation/b.PNG)

Graded C in Home Page:

![](https://github.com/ratnavalli24/ASE-Project/blob/master/Increment%202/Documentation/c.PNG)

Home Page Statistical Report:

![](https://github.com/ratnavalli24/ASE-Project/blob/master/Increment%202/Documentation/d.PNG)


**Implementation & Deployement (using Android/Angular.js/Bootstrap)**

Login/Register Page:

![](https://github.com/ratnavalli24/ASE-Project/blob/master/Increment%202/Documentation/Login-Register.PNG)

Login Page:

![](https://github.com/ratnavalli24/ASE-Project/blob/master/Increment%202/Documentation/Login%20Page.PNG)

Firebase Authentication:

![](https://github.com/ratnavalli24/ASE-Project/blob/master/Increment%202/Documentation/Firebase%20Authentication.PNG)

Home Page:

![](https://github.com/ratnavalli24/ASE-Project/blob/master/Increment%202/Documentation/Home%20Page.PNG)

Step 1) Visual Recognition:

![](https://github.com/ratnavalli24/ASE-Project/blob/master/Increment%202/Documentation/Visual%20Recognition.PNG)

Step 2) Alert:

![](https://github.com/ratnavalli24/ASE-Project/blob/master/Increment%202/Documentation/Image%20Uploaded.PNG)

Step 3) Clarifai:

![](https://github.com/ratnavalli24/ASE-Project/blob/master/Increment%202/Documentation/Clarifai%20Api.PNG)

Sentiment Analysis/ Translate/ Weather API:

![](https://github.com/ratnavalli24/ASE-Project/blob/master/Increment%202/Documentation/All%20Apis.PNG)

Google Geo Location Api:

![](https://github.com/ratnavalli24/ASE-Project/blob/master/Increment%202/Documentation/Geo%20Location.PNG)

**Project Management:** 

Following are the screenshots of the Issues and Burndown chart in ZENHUB:

![](https://github.com/ratnavalli24/ASE-Project/blob/master/Increment%202/Documentation/Zenhub%202.PNG)

![](https://github.com/ratnavalli24/ASE-Project/blob/master/Increment%202/Documentation/Zenhub%201.PNG)

Implementation status report:

![]()

**Work completed:** 

Description

Responsibility (Task, Person)

Time taken (#hours)

Contributions (members/percentage)

**Work to be completed**

Description

Responsibility (Task, Person)

Time to be taken (estimated #hours)

Issues/Concerns

**Bibliography** 

www.stackoverflow.com

www.youtube.com

www.ionicframework.com


