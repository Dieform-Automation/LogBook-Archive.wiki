# Technology
## Front End
- React with TypeScript
- Emotion (CSS-in-JS package)

## Back End
- PostgreSQL (Provisioned by GCP)
- Firebase Authentication
- Firebase Application Hosting
- Express Web Server

# Architecture
The web client will be a single page application (SPA) developed in React. We chose this technology for our front end since it is tried and tested and is used to build numerous commercial applications. It also provides a rich ecosystem of tooling, extensions, and community support that greatly improves the development experience. 

For our database solution we have chosen PostgreSQL which can be provisioned through Google Cloud Platform (GCP). This reduces our development overhead by not having to manually host and deploy our database. GCP takes care of things like load balancing, scaling, and data redundancy. Another reason for choosing this option was to reduce friction when handing over the final software product to the client.

To facilitate communication between our database and SPA we will make use of a REST API developed with Express, a web server toolkit. Each database operation will be exposed through a REST endpoint which can queried from the client side. The API will require authentication to prevent any unauthorized use.  