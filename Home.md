# Introduction to Software Design and Engineering Final Project 
Welcome to the introsde-FinalProject-client wiki!

Student name: Muhamad Hisyam bin Saimin

For this project, I have worked alone and hence the application is made to fulfill the requirement  of a single student. 

Email: muhamad.binsaimin@studenti.unitn.it

## Technology used:

* The application was developed in java language
* Eclipse Jee Neon was used as the Integrated Development Environment  (IDE).
* SQLite was used to store the data at the database layer
* All five layers were deployed with Heroku. 
* The project used both RESTful and SOAP messaging protocol 
* Apache Ant was used for automating the software build processes.


## Project Architecture 

![alt tag](https://github.com/sdeFinalProjectHisyam/introsde-FinalProject-client/blob/master/16395859_1505867256090983_1079867728_n.jpg)

## Local Database Layer

Local database layer communicates directly with the local database (SQLite DB). Mainly this service includes persistence and retrieval related tasks. The layer is developed using SOAP.

## Adapters layer

Adapters layer link the application to the outside world in terms of data. This layer extracts, fetches data from various different data sources. These services fetch data from external APIs and for this project the external API used are Foresmatic API and Quoteondesign API. It fetches a random quote one from each of the APIs and used in the client layer to give motivation to the user to keep on hitting his goals. This layer uses RESTful service.

## Storage Layer

Storage layer is responsible for handling all data related requests. Mainly, this service include persistence and retrieval related tasks. This layer sit on top of database and provide data to storage, business-logic, process-centric and lastly to the client layer. This module an talks to Local Database Service (SQLite DB) and to external API adapter (Foresmatic API and Quoteondesign API). The module use RESTful service.


## Business-logic Layer

￼Business Logic layer receives requests from the client layer and it gets data from the storage layer and processes it to send results back. Here in this layer is where it computes and check if whether the keyed in goal value hit the current goal value set in the DB. The module use RESTful service.

## Process-centric Layer

Process centric layer serve all requests coming directly from users (from application interface).  
It serves as gateway to all modules which reside under it. This layer redirect the request to the proper underlying service or a set of services. Specifically it update the new value of goal keyed in by user by passing the value to the storage layer and called the business-logic layer and compare this value to the goal value set in Goal table of the database. This module also call the storage layer to update goal, and get motivation quote. The module use RESTful service.

## Client layer

Client layer provide the way through which a user interacts with an application.<br/>

For this project I have used only console application and the application is implemented for a fixed one user.<br/>

When the application is run there is a introduction print for the user and user need to enter ‘Y/y’ to continue before being displayed to the main menu.<br/>

This application will help the user to control his everyday physical activity, sleep and water consumption.It measure the amount of steps taken, hours of sleep took, and the amount of water consumed everyday.<br/>

If the goal is hit a congratulation message is displayed with a quote from Foresmatic and if the goal is not hit quote from Quoteondesign is shown.<br/>

This service communicate with the process-centric and business logic service.<br/>

At the main menu, user should type the number of operation that he wants to execute.

## The console application :

	
```
Welcome to LIFECOACH APP!
 
This application will help you to control your everyday physical activity, sleep and water consumption. 
 
 -- Compare the amount of steps you took
 -- Note the hours of sleep you took  
 -- Note the amount of water you consumed 

It is recommended to make at least 3000 steps every day, sleep 8 hours per day and drink at least 3 litres of water.

You can however change the goals.

Continue(Y/N)
```
## Main Menu 

```

 MAIN MENU'

1 - Print your current information
2 - Key in the amount of steps you made today and check goal
3 - Key in the hours of sleep you get last night and check goal
4 - Key in the the amount of water you consume today (in litres) and check goal
5 - Set the goal - number of steps you should make, at least 3000 recommended
6 - Set the goal - hours of sleep you should get, at least 8 hours recommended
7 - Set the goal - how many litres of water you should drink, at least 3 litres recommended
8 - Print all the current goals 
0 - Exit
```


*Work submitted in partial fulfillment for the course of Introduction to Service Design and  Engineering - University of Trento, Italy*
