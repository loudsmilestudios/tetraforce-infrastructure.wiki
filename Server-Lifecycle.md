# Server Lifecycle

[Server Requested] -> [Lambda requests ECS container] -> [DynamoDB table updated] -> [Client connects] -> [Game Loop] -> [Server Exit] -> [DynamoDB Cleanup]

1. Client requests server via API `POST /create_server`

2. Lambda requests container from Amazon ECS Fargate

3. Server register in DynamoDB table

4. Clients connects to from connection information received from `GET /get_servers`

5. Server runs until it exits due to timeout or API request from `POST /stop_server

6. CloudWatch event triggers lambda function to remove server from DynamoDB table