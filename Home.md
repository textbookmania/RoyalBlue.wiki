# What is Textbook Mania?
Text Book Mania is a way computer science (ICS) students, attending at the University of Hawaii at Manoa (UHM), can exchange their textbooks more easily and more actively. This project is developed as a direct way for ICS students to exchange their textbook without using other web application such as craigslist.

Text Book Mania is a web application that is built upon the meteor web framework. If you are not familiar with Meteor please visit their [wiki page](http://docs.meteor.com/#/full/quickstart). If you don't fancy the wiki page, [meteor's](https://www.meteor.com/) website would make a good start to learn about meteor without the overflowing amount of information. 

Text Book Mania also utilizes the University of Hawaii at Manoa CAS system so an account (MYUH, Laulima, gmail) with University of Hawaii at Manoa is needed to use this application. If you have an account with University of Hawaii at Manoa please proceed to installation of the application.

# Usage

1. Download the web application from our [GitHub](http://textbookmania.github.io/RoyalBlue) page
2. Extract it to your local repository directory.
3. bring up Git shell (Mac, Linux, or Windows). If you are using the terminal (Mac, Linux) or Windows Powershell then cd into your Github directory.    
4. cd into the app directory, then execute: 

```
meteor --settings ../config/settings.development.json
```

The settings file is needed to provide CAS parameter information. Note that you won't be able to successfully login until you edit the [settings.development.json](https://github.com/ics-software-engineering/meteor-example-uh-cas/blob/master/config/settings.development.json) file to indicate that your UH account should be one of those allowed to login.


# Credits
Developing a software implementation is one heck of a ride. There are ups and downs in our journey and we want to commemorate those who helped us along the way to get us Text Book Mania deployed and ready to service UHM ICS students. 

### Teams
We want to credit the team that helped us

1. Team Light Steel Blue 
   - Implementation 

2. Team Tomato 
   - Student page 
   
3. SkyBlue 
   - UI design 
   - Discord

4. Professor Johnson 
   - [Meteor Template](http://ics-software-engineering.github.io/meteor-application-template/)

### Applications 
We want to credit the applications that helped us achieve this web application

1. [Meteor](https://www.meteor.com/)
2. fontawesome : fontawesome
3. email
4. momentjs : moment


