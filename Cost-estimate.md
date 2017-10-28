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

[Pricing page](https://aws.amazon.com/lambda/pricing/)

The cost of Lambda is based on the number of requests for functions and the time the code executes.

#### Requests

There are CloudFront and API Gateway in front of Lambda functions, and all requests to the public APIs are cached in the CloudFront for 10 seconds. So, the total number of requests is:

```
10 (APIs) * 6 (requests/1 minute) * 5 (minutes) = 3000 (requests)
```

Since it takes $0.0000002 per request, the total cost is:

```
3000 (requests) * 0.0000002 (USD/request) = 0.0006 (USD)
```

#### Duration

Assuming each API call takes 500ms, the total duration is:

```
3000 (requests) * 500 (ms/request) = 1500000 (ms)
```

Since the memory size for public APIs is 128MB, it takes $0.000000208 per 100ms. So:

```
1500000 (ms) / 100 * 0.000000208 (USD/100ms) = 0.00312 (USD)
```

### Amazon API Gateway

[Pricing page](https://aws.amazon.com/api-gateway/pricing/)

The cost of API Gateway is based on the API calls you receive and the amount of data transferred out.

#### API Calls

As well as Lambda, there is CloudFront in front of API Gateway and all requests to the public APIs are cached in the CloudFront for 10 seconds. So, the total number of requests is:

```
10 (APIs) * 6 (requests/1 minute) * 5 (minutes) = 3000 (requests)
```

Since it takes $3.50 per million API calls, the total cost is:

```
3000 (requests) / 1000000 * 3.5 (USD/million req) = 0.0105 (USD)
```

#### Data Transfer Costs

You will be charged for *out-to-Internet* data transfer, and the data from API gateway is transferred to CloudFront, the cost is merely $0.

### Amazon DynamoDB

### Amazon S3

### Amazon CloudFront
