We estimate the LambStatus system takes just *$1 to handle 30,000 visitors*. This page explains how we calculated the cost.

### Assumptions

We assume that the details of the 30,000 visitors are like this:
* 30,000 unique users visit your status page for *5 minutes*. A status page usually gets very low traffic and occasionally huge traffic. 
* They visit only the top page. The top page usually gives them enough information to know the service status.
* 10,000 visitors from US, 10,000 visitors from Europe and 10,000 visitors from Asia.

Also, when 1 user visits the status page, the client sends these requests:
* 8 requests to load assets like html and js. The data transfer size is 100KB in total.
* 10 API requests to load dynamic data like an incident status. The data transfer size is 5KB in total.

Finally, there are some assumptions about the infrastructure and AWS:
* The region is us-west-2.
* Free tier offers that expire 12 months are *expired*. API Gateway, S3 and CloudFront fall under this category.
* For free tier offers that never expire, free requests and capacities are still remaining. DynamoDB and Lambda fall under this category.

### Related AWS services

We consider the costs of AWS Lambda, Amazon API Gateway, Amazon DynamoDB, Amazon CloudFront and Amazon S3. Other services like Amazon Cognito and Amazon SNS are used slightly, but their costs are too small to consider.

### AWS Lambda

### Amazon API Gateway

### Amazon DynamoDB

### Amazon S3

### Amazon CloudFront
