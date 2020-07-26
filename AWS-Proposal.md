Here is my AWS Cloud solution for TetraForce's online servers. While it seems relatively complex at first, it's a relatively a simple solution once you are familiar with AWS. Through this solution, your game code can stay exactly the same with little to no change. Though, you would be able to create a GUI within the game client if desired.

All of the suggestions here will keep the project in the free tier and less than $15 a month after the free trial period ends.

# Elastic Container Service Cluster v0.1.0

Intially, I think just running an ECS cluster with server tasks would perfectly furfill the game's needs.. Because of budget reasons, I suggest the cluster be a `t3.micro` auto-scaling group with a max size of 1. After scaling up, a `c5` series may be better, but for the current scale and scope, the `t3` will work just fine.

<img src="images/awsV0.1.0.png" alt="v0.1.0 Infrastructure"/>

In the setup diagram shown above, servers would be started and stopped based upon a preconfigured task definition. Project admins would go into the service to create and stop server tasks as necessary and the server's IP and port would have to be manually grabed. (Though with an ASG of 1, only the port will change per server.)

As a note, ECS automatically logs container's stdout to AWS CloudWatch logs for easy access and allows for additional monitoring if needed.

# Server API v0.2.0

To allow for users to create and get servers themselves, I suggest creating a public facing API of serverless microservices using API Gateway and Lambda.

<img src="images/awsV0.2.0.png" alt="v1.0.0 Infrastructure"/>

In the diagram above, API Gateway is used for an API endpoint and routing HTTPS requrest to serverless functions, called Lambdas. In Godot, you can just the [HTTPRequest](https://docs.godotengine.org/en/stable/classes/class_httprequest.html) object to interact with this API or use AJAX to .

The big win here for using serverless is that it will not takes space on your cluster and will only generate costs when being invoked. Which for low traffic, free tier or not, will cost less than $0.01. Of course, with larger amounts of traffic, it will gradually start generating costs. So it's cheap and self-managed.

## Serverless Functions

### Get Server

When passed a task id, the function will return `200` with the ip, port, and status of the task or if not found `404`. The status is to indicate whether or not the server has finished intializing.

### Create Server

Will start a new task in the ECS cluster using the SDK. Will return a `200` and the task id of the newly created server.

### Stop Server

Will take a task ID as an input and will shutdown that task using the SDK. Will return `200` if task is successfully stopped and `404` if the task does not exist.

# Authentication & Save Data v0.3.0

So as of `v0.2.0` anyone could stop or start any server. A Cognito User Pool could be created, think managed authentication system. AWS Simple Storage Solution (S3) can also be used for transfering save files to and from the game server.

<img src="images/awsV0.3.0.png" alt="v1.1.0 Infrastructure"/>

With Cognito, a task could then be tagged with an owner. Then, the lambda could verify that only the owner can delete it. This can also help reduce spammy requests.

With API Gateway, it can be setup to require authentication to do any tasks against the API or just when creating and deleting game servers.

For save file transfers, the client can be setup to upload server files to an API endpoint server on create and the server can be setup to upload the save files before stopping. Either a new endpoint can be created or the stop server will return a url to save game file. S3 in this case just works as a place to store files. It can be configured to automatically just delete old files.

# Additional Ideas (Future)

- ### Server List
    
    Create endpoint on tasks that broadcasts the server's name. New function can be added to API to list servers.

- ### Match Making

    A lambda could be created to select a public server for a player to connect to based on certain criteria such as player count or CPU utilization.

- ### CloudWatch Dashboard

    With the logs going to CloudWatch logs, a dashboard can be setup to show server health and display a log query or other useful information.

- ### Server Timeout

    A lambda function can be setup to kill any tasks that have not had a "stay alive" request from the owner within an hour.

- ### Server Owner Transfer

    Setup an endpoint to transfer ownership of a server from one player to another. This can especially be useful if server timeout is implemented.

- ### Run Kubernetes on AWS

    The same infrastructure here could be used, but ECS can be swapped out with a Kubernetes cluster. AWS even has a service to manage the master node and even other nodes, but at a small scale it's not very cost effective. At a larger scale however, the pricing can become a decimal.