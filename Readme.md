# mAId
Medium clone for lazy writers. mAId utilizes GPT-3 neural network in order to help lazy writers create awesome articles. Also, the future belongs to robots so might as well start getting used to it.

# Stack Used
**JavaScript | React | Redux | Node.js | Express | SQL | HTML | CSS | Git**

# Getting started
1. Clone the repo
* `git clone https://github.com/martingaida/medium-clone.git`
2. Install dependencies from the root directory
* `npm install`
3. Create a POSTGRESQL user with CREATEDB and PASSWORD in PSQL
* `CREATE USER <name> WITH PASSWORD '<password>' CREATEDB`
4. Create .env file based on the example of .env.example found in the root directory
5. Enter your username, password, database name, etc. in your .env file
6. Add the following proxy to your package.json file within your 'frontend' directory (make sure to match your PORT number to the one specified in your .env file)
* `"proxy": "http://localhost:8080"`
7. Create the database, migrate and seed models
* `npx dotenv sequelize db:create`
* `npx dotenv sequelize db:migrate`
* `npx dotenv sequelize db:seed:all`
8. Navigate to backend directory and start the server
* `npm start`
9. Navigate to the frontend directory and start the server. If a browser doesn't open navigate to address specified in step #6
* `npm start`
10. You can start using the website with a 'Demo' account or register

# Features
* An authenticated user can create/read/edit/delete a story
* An authenticated user can create/read/edit/delete a comment