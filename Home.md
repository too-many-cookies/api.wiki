# API v1 Documentation

## Overview
The API is built with Express, a web framework built on top of Node.js. Express provides mechanisms to handle different HTTP verbs at different URL paths, use ports for connecting to different services, and add middleware to process requests. We have leveraged Express to send and retrieve data to and from our MySql database.

## Prerequisites
In order to run the API locally, you must have MySql installed on your machine. It is also required that you have a copy of the Operational Analytics database. Information regarding the database can be found at the [Operational Analytics Database wiki](https://github.com/too-many-cookies/database/wiki).

## Getting Started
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

Information about specific endpoints can be found at [here]()




