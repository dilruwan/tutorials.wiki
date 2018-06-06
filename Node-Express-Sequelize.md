https://arjunphp.com/build-restful-api-using-node-express-sequelize/
https://arjunphp.com/restful-api-using-async-await-node-express-sequelize/

npm install -g sequelize-cli express-generator

Project setup
Lets create an Express app named "todos-manager"

express --view=pug todos-manager

install Sequelize ORM and mysql2 dialect.

cd todos-manager && npm install
npm install --save sequelize
npm install --save mysql2


Initializes sequelize
let use the CLI to generate migrations, seeders, config and models directories and config file.
sequelize init // final, Initializes project with sequelize cil

Database Configurations
Now config.json file which is located at config\config.json

Create Models and Migrations

Now again we gonna use sequelize cli command to generate model and migrations files.

sequelize model:create --name Todo --attributes title:string,description:string

Above command generates a todo.js file in the PROJECT_ROOT/models folder as well as a -create-todo.js migration file in the PROJECT_ROOT/migrations folder. will be the date the model was generated.

Run Migrations

You can create database tables by running migrations with:
sequelize db:migrate

Implementing the API calls with Express Routes

Let’s create a file called todos.js in routes directory with following code:

var express = require('express');
var router = express.Router();
var model = require('../models/index');
 
// middleware to hanlde errors 
const awaitErorrHandlerFactory = middleware => {
    return async (req, res, next) => {
        try {
            await middleware(req, res, next);
        } catch (err) {
            next(err);
        }
    };
};
 
/* GET todo listing. */
router.get('/', function(req, res, next) {

});
 
 
/* POST todo. */
router.post('/', function(req, res, next) {

});
 
 
/* update todo. */
router.put('/:id', function(req, res, next) {
 
});

 
/* GET todo listing. */
router.delete('/:id', function(req, res, next) {

});
 
module.exports = router;

----------------------

Now require todos.js file inside the app.js file just like other route files.

var todosRouter = require('./routes/todos');

app.use('/todos', todosRouter);

List of todos

Lets write a api call to get list of todos, Open your todos.js file and update get method with following code.

/* GET todo listing. */
router.get(
  "/",
  awaitErorrHandlerFactory(async (req, res, next) => {
    const todos = await model.Todo.findAll({});
    return res.json({
      error: false,
      data: todos
    });
  })
);

-----------------
=================================================================================================


https://scotch.io/tutorials/getting-started-with-node-express-and-postgres-using-sequelize
https://github.com/waiyaki/postgres-express-node-tutorial

Create mysql database and update src/config/config.json accordingly

cd server
npm install


////////// $ sequelize model:create --name Todo --attributes title:string
////////// $ sequelize model:create --name User --attributes name:string

sequelize db:migrate

npm start

.env from .env.dist

////////// $ sequelize seed:create --name user_seeder

Install sequelize globally or use node_modules/.bin/sequelize
sequelize db:seed:all



TRY 
$ node_modules/.bin/sequelize db:seed:all

sequelize db:seed --seed 20180514035929-books_seeder

sequelize db:seed:undo --seed 20180514035929-books_seeder


///////// sequelize db:seed:undo:all


>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>
Replaced

const fs        = require('fs');
const path      = require('path');
const Sequelize = require('sequelize');
const basename  = path.basename(module.filename);
const db        = {};

let options = {
    host: process.env.DB_HOST,
    dialect: process.env.DB_DIALECT
};

let sequelize = new Sequelize(process.env.DB_DATABASE, process.env.DB_USERNAME, process.env.DB_PASSWORD, options);

------

DB_DIALECT=mysql
DB_HOST=127.0.0.1
DB_DATABASE=library
DB_USERNAME=root
DB_PASSWORD=password

<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<






















































































