# Project Proposal

## Outline
The focus of our project is to create an application for managing the shipping and receiving of machined parts at Dieform. Based in Mississauga, Dieform is a company that specializes in engineering solutions surrounding metalworking, automotive production machining and welding fixturing. The company’s clients include Tesla, BMW, Toyota, Ford and GM. Hundreds of parts are moved through the shop daily,  all of which need to be tracked throughout the machining process. For our capstone we will be working very closely with DieForm to create a solution for managing the shipping and receiving of these parts.

## Team Members & Roles

Hamza Basrai
* Project Manager
* Front-end engineer

Amar Jasarbasic
* Back-end engineer

## Objectives

The following are objectives we want to complete for our capstone:
* Automatic inventory logging
* Generating packing slips
* Automatic creation of work orders
* Visualization of work order progress (how many parts completed) 

## Expected/anticipated architecture

* **Front-End:** We will be using React with TypeScript for the front-end of our Logbook web app.
* **Back-End:** We will use Firebase for hosting and authentication of our web app. We will be running a PostgreSQL server on GCP to store all data related to parts and orders. Our web app will make calls to our PostgreSQL server using a REST api.

## Anticipated risks (engineering challenges, etc.)

React is a new framework for both myself and Hamza, although we are both experienced Angular developers, switching to a new framework may come with some unintended consequences. We have taken many steps to ensure that we hit the ground running when we start implementing the project. We spent our entire winter break learning React from the ground up and consulting friends who are React developers about best practices to follow when working with the framework. 

Furthermore, another challenge that we might face is handing off the project over to DieForm after our Capstone term is complete. For every design/infrastructure decision we’ve made so far, we look at how it will impact the handover process once we are done. For example: when making a Google Cloud Platform (GCP) account we asked DieForm to create an email for us in their G-Suite account. This way, we won’t have to transfer over the PostgreSQL server from one account to another when we leave. 

## Legal and social issues

Security is our number one priority for this web app. The data that flows through the system we are building is integral to DieForm’s business. If the data is leaked in any way, DieForm’s competitors can benefit from knowing exactly which parts and how much inventory is manufactured at DieForm. If we as developers are not mindful of the security vulnerabilities of our system and take active steps to patch them, we can jeopardize DieForm’s entire business.



