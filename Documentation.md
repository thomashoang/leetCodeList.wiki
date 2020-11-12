This page will be notes / step by step on creating this project.

# Set up repository
* Create github repository and set it up to be able to push

# Back End
1.  Install packages: node, express, nodemon, mongoose, concurrently
 * node is a back end environment
 * express is a backend framework for node
 * nodemon reruns the server if there are changes to the server
 * mongoose is object data modeling (ODM) library that we will use to connect to our mongoDB, create data schemas, and manage data

2.  Set up a basic server
* Can use https://expressjs.com/en/starter/hello-world.html as a reference
* We want to change the port that the server is listening on because the client will be listening on port 3000. We will change the server port to 5000.
