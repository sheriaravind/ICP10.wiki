Name - Aravind Sheri, Class ID - 36, Team - 10-2

Technical Partner : Sharath Koppu, Class ID - 13, Team - 10-2

Wiki Link : https://github.com/sharathk91/ASE-ICP-Spring-2018/wiki/ICP-%2310:-Deployment-of-Application-into-Heroku

Problem Statement:
Make changes to Heroku app:
1. Change the web service needed for your project and deploy it to cloud

Source Code: https://github.com/sheriaravind/ICP10

Steps involved in Creating the application and deployment in Heroku Cloud:

1. Created an account in Heroku so that we can create web application and deploy in the Heroku cloud.
2. Created an application which takes an image and predicts the image and produces image predictions.
3. For predicting the image we used Clarifai API so that a tourist can predict an image that he is not familiar with in a 
   remote place or different traffic signals that are completely different from his native place.
4. Opened the command terminal in the project location so that we can run the commands and push the application into 
   Heroku cloud.
5. Signed into Heroku account using 'heroku login' and provided user email and password to login into the account.
6. Created an app in the Heroku account so that it will create two links for pushing the code into remote Heroku Git 
   location and also for fetching the application remotely. (heroku create)
7. After creating the app in Heroku we need to push the code into Heroku Git location so that the application can be 
   remotely accessible.
8. git push --set-upstream https://git.heroku.com/young-brook-37516.git master is the command to push the code into remote 
   Heroku Git location.
9. After pushing the code we can open the through Heroku local web or we can open the application using Open App in the 
   Heroku app that is created.
10. By this methodology we can create applications and deploy remotely.

Screenshots:
![Heroku Profile](https://raw.githubusercontent.com/sheriaravind/ICP10/master/Documentation/Images/Profile%20in%20Heroku.PNG)

![Heroku Profile](git push --set-upstream https://git.heroku.com/young-brook-37516.git master)

![Project](https://raw.githubusercontent.com/sheriaravind/ICP10/master/Documentation/Images/Project.PNG)

![Application created in Heroku](https://raw.githubusercontent.com/sheriaravind/ICP10/master/Documentation/Images/Created%20Heroku%20App%20and%20pushed%20into%20git.PNG)

![App setup in Heroku](https://raw.githubusercontent.com/sheriaravind/ICP10/master/Documentation/Images/Application%20Setup%20in%20Heroku.PNG)

![App in Heroku](https://raw.githubusercontent.com/sheriaravind/ICP10/master/Documentation/Images/Application%20in%20Heroku.PNG)

![Application](https://raw.githubusercontent.com/sheriaravind/ICP10/master/Documentation/Images/Application.PNG)

![Image Prediction](https://raw.githubusercontent.com/sheriaravind/ICP10/master/Documentation/Images/Image%20prediction.PNG)
