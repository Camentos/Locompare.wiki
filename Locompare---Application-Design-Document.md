# 1. Introduction  
For more details on the research and background of this project, please refer to the [other page](https://github.com/Alvin-idMaster/672-Alvin_Anastasios/wiki/Introduction-and-Background).  
  
## 1.1. Purpose  
As the name suggests, the main function is to be a tool to help people to compare locations, based on factors that each user’s prioritize. These factors include, but not limited to food, cultures, entertainment, costs. This application is proposed as a solution which was initially proposed to tackle an extreme fear of changes - called metathesiophobia. We notice that in general, everyone is resistant towards changes because we tend to enjoy having routines and comfort zones. However, this may actually cause uncountable losses of opportunity costs in the long run, such as enjoyment, exploration, friends.  
  
We believe that Locompare could help people to overcome the impression that there is no other place like home. By doing comparisons, Locompare aims to tell people that perhaps the grass are indeed greener on the other side. To the very least, our proposed solution could lessen the shock caused by being at different locations.  
  
## 1.2. Scope  
This design document serves as a reference to the final results that the contributors have discussed. By final results, we are referring to things that will be developed and by no means refers to the ultimate end of the application as product.  
  
## 1.3. Glossary  
To avoid misunderstandings, below are some terminologies that will be often used throughout this document. This section will elaborate what they refer to.  
  
**Location :** One of the aspect that will be compared in the application. This will most often refer to countries. However, the talk of comparing towns, cities, or even neighbourhood did arise. This term may refer to those as well.  
  
**Factor :** Another aspect that will be compared in the application. Since there are many things to consider to visit a certain location, such as food, lifestyle, cost, etc., it is decided to refer to such considerations as a factor.  
  
**The App :** Refers to the application, Locompare.    
  
# 2. Use Cases  
To explain the features, below are several personas and a few specific scenarios.  
  
## 2.1. Actors  
### 2.1.1. Andy
Andy is a male student, 19 years old. He is currently deciding which university to attend to further his study.  
### 2.1.2. Bob  
Bob is a male professional, 26 years old. He is deciding which branch office he should relocate, that is suitable to his current eating habit and lifestyle.  
### 2.1.3. Cindy  
Cindy is a female student, 20 years old. She needs to decide which scholarship offers she should take since it will mean that she has to move out of her current location.  
### 2.1.4. Dan  
Dan is a 40 years old family man. He is deciding whether he should accept offer to move together with his family to different town.  
### 2.1.5. Evan  
Evan is a single, 38 years old male who is at the peak of his current career path. He is trying to find a new place for a new career path.  
### 2.1.6. Fanny  
Fanny is a 62 years old retired lady, who currently needs to adapt to a new living place because she is moving with her son's family.  
### 2.1.7. Greg  
Greg is also retired and 65 years old. He is finding a place to retire in order to fulfil his spiritual needs.  
### 2.1.8. Helen  
Helen is a 36 years old housewife, who is choosing a school in different town for her son.  
  
## 2.2. Scenario  
Below are some detailed scenarios that represent most common usages for Locompare.
### 2.2.1. Scenario 1: Bob Is Relocating  
Bob is a Singaporean. After finishing school at the age of 21, he had been working in Singapore for 5 years. He is single and focusing on career. As a result of good performance, he is offered to be promoted as a branch manager and relocation as a result. Since this is an offer, his superior tells him that he could choose to be relocated between Seoul, Taipei or New York. He then is given time to think of the offer. At home, he uses the app to compare Singapore, Seoul, Taipei and New York - Their climate, lifestyles, traffic condition, safety, food, working environment, living cost. And since he likes to eat, he focuses more on what kinds of food are actually available in each of the four country to decide which country he should choose to relocate. Finally, he feels that he should choose Taipei because according to the information, Taipei has the closest type of food, that makes him feel like home in Singapore. While on the other hand, Taipei is relatively less crowded - something that Bob had been avoiding throughout his life in Singapore.  

### 2.2.2. Scenario 2: Helen and Family (Part I)  
Helen and her family are Greek. They lived in Athens. She is a housewife and she is married with 1 son. Her husband is relocated for to Koln, Germany. First of all, she is looking to find a good school that suits to her son’s interests. Her son is going everyday football training and he likes to play bowling and going out with his friends to the cinemas. She is using the application to compare towns around Koln, to see if there are any facilities suitable for her son. This way, the app helps the family to relocate and adapt to the new living place. Helen and her husband also use the comparison results to choose where exactly they should rent a place to live in.  
  
### 2.2.3. Scenario 3: Helen and Family (Part II)  
After some time, Helen’s son received a football scholarship but has to pursue his study in Washington, United States. Since his son already has some friends in Washington, he is way too eager to go. Being closer to her son, Helen decides to move together with him to Washington. But before they go, Helen and her husband uses the app to compare Washington, Koln and her origin in Athens just so that she knows what kind of place she will be living in. This way, she can still be near to her son and be prepared and reduce the effects of any culture shock that she may be having in the future.  
  
# 3. Design Overview  
## 3.1. Screen Flow  

The LOCOMPARE mobile application has two main features:
* To compare two or more locations based on pre-determined factors, which are then presented through tables side-by-side. This is called the **Table View**.
* To get information in general on how similar a certain location in comparison to other countries in the world. This will be presented via colored map. This is called the **Map View**.

### 3.1.1. Table View
This feature mainly functions for the case like Helen in scenario 3. As soon as Helen starts Locompare, she will see the following screens and actions:  

![Paper prototype showing how the most common use case will occur.](https://dl.dropboxusercontent.com/u/17657334/paperprot_web.jpg)
  
The main task will normally occur in the following order:  
* Tapping the dropdown list and selecting location 1.
* Tapping the dropdown list and selecting location 2.
* (Optional) Tapping the dropdown list and selecting location 3.
* Tapping the ‘Compare’ button.
* Browsing through the comparison table.
  
There will also be an optional and back function throughout to recover from mistakes:  
* In the home screen, the default position is portrait. Users then can access the feature 2 (described below) by rotating the screen to landscape.
* In the location selection screen, if Helen accidentally chose the wrong location, she can tap and drag away the pin to remove it and select the right location.
* In the comparison table screen, the similarity rating (in %) is already determined by the data. However, Helen may reduce or increase the similarity rating herself by tapping and dragging the slider since everyone has subjective standards.


### 3.1.2. Map View  
This feature works best for the case like Bob in scenario 1. Since Bob is more concerned about food in different countries, he can use the map view to explore various locations. This is achieved by:
* Rotating his device landscape.
* Tap and select location from the dropdown list.
* Tap to select a factor from the palette on the left.
* (Optional) When Bob tilt his device to portrait, he will switch to the Table View (described above).

The map is changing colours and interact with the selections of the pallette and Bob can zoom in and to change factors and see different results, which can help him to decide the closest place to his interests, to relocate. 
                                                         
![Paper prototype for the Map View.](https://dl.dropboxusercontent.com/u/17657334/paperprot2_web.jpg)  

## 3.2. Interface
Application design is very simple and easy to used from the users.The linear process of using the application it increase the usability of it.

   ****1st step** - Selection method of comparison and analysis**.  
          By the rotation of the device or screen the users they have the opportunity to choose to take the comparison between two location or to compare their location by choosing specific factors.

   ****2nd step** - Selection of the locations**.
The user they can click on the location button and by scroll down to choose their locations which allocated with alphabetical order.

   ****3rd step** - Determination of factors**.
The selection of the factors attain by the clicking the button of specifics buttons.

   ****4th step** - Visualization of the comparisons**
For the first way of comparison the results appears in table and for the second way the application present the painting maps. Both of the graphic ways to present, they give the opportunity to the users understand easily the comparisons.