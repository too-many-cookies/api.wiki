# API v1 Documentation

## Overview
The API is built with Express, a web framework built on top of Node.js. Express provides mechanisms to handle different HTTP verbs at different URL paths, use ports for connecting to different services, and add middleware to process requests. We have leveraged Express to send and retrieve data to and from our MySql database.

## Prerequisites
In order to run the API locally, you must have MySql installed on your machine. It is also required that you have a copy of the Operational Analytics database. Information regarding the database can be found at the [Operational Analytics Database wiki](https://github.com/too-many-cookies/database/wiki).

## Getting Started
**Note** - It is recommended that you follow our deployment guide found [here](https://github.com/too-many-cookies/orchestration/wiki/), but if you'd just like to run the API separately, follow these directions


Clone the repository and create a .env file in the project's root directory. The .env file should contain the following fields:

- STATUS: "development" or "production"
- PORT: The port you want the application to run on. Default is 3001
- SQL_PASS: Your MySql password
- HOST: The host URL of the MySql database. Defaults to "localhost"
- DB_NAME: The name of the operational analytics database. Should be set to "operational_analytics"
- USER: Your MySql username. Defaults to "root"

Once your environment variables are set up, start the server by running 
```bash
npm run start
```

Information about specific endpoints can be found [here](https://github.com/too-many-cookies/api/wiki/Endpoints).

## Primary Dependencies

### Body-parser
Body-parser is a body parsing middleware for Node.js. It validates inputs from the front end before they are used by the API's handlers.

### Dotenv
Dotenv is used to load environment variable from .env files

### Express
Express is a Node.js web framework that handles routing.

### Mysql2
MySql2 is a MySql client for Node.js. It is used to connect to and perform queries on the operational analytics database.

### Nodemon
Nodemon automatically restarts the Node server when changes are made. It is used to aid in development.




