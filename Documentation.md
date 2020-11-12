This page will be notes / step by step on creating this project.

# Set up repository
* Create github repository and set it up to be able to push

# Back End
1.  Install packages: node, express, nodemon, mongoose, concurrently, dotenv
* node is a back end environment
* express is a backend framework for node
* nodemon reruns the server if there are changes to the server
* mongoose is object data modeling (ODM) library that we will use to connect to our mongoDB, create data schemas, and manage data
* dotenv will put variables from the .env file into the global object process.env which is provided by node.js reference: https://medium.com/@trekinbami/using-environment-variables-in-react-6b0a99d83cf5

2.  Set up a basic server
* Can use https://expressjs.com/en/starter/hello-world.html as a reference
* We want to change the port that the server is listening on because the client will be listening on port 3000. We will change the server port to 5000. We need to set up the port for when in production. Create a .env file, don't forget to add it to the .gitignore file. In this file set port=http://localhost:5000. In the server we set port = process.env.port || 5000
* Remove app.get() we will use express router to separate routes from the server file
* Let's add some middleware. We can do this by writing app.use() and pass the middleware as a parameter. We will be using express.json which is a body parser that allows us to parse incoming requests with JSON payloads.
