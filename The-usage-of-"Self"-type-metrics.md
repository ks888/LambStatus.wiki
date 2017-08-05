This page explains how to use "Self" type metrics.

## What is it?

"Self" type metrics is one of metrics types, like "CloudWatch" type. Unlike other metrics types, the data points of "Self" type metrics are not automatically collected and you need to submit them via LambStatus API.

This type would be helpful if you're using your own monitoring system or LambStatus does not support your monitoring service yet.

## Usage

1. Create an API key

   The LambStatus API calls require an API key in the call header. To create it, visit the "Settings" page at first. There are a list of API keys.

   <img src="https://raw.githubusercontent.com/wiki/ks888/LambStatus/images/SelfTypeMetrics1.png" width="600">

   If there is a key already, you don't need to create a new one. If not, click the "+" icon and then click the "SAVE" button.

   <img src="https://raw.githubusercontent.com/wiki/ks888/LambStatus/images/SelfTypeMetrics2.png" width="600">

2. Create a metric

   Next, create a "Self" type metric. Visit the "Metrics" page at first, and then click the "+ Metric" button.

   <img src="https://raw.githubusercontent.com/wiki/ks888/LambStatus/images/SelfTypeMetrics3.png" width="600">

   Choose the "Self" option.

   <img src="https://raw.githubusercontent.com/wiki/ks888/LambStatus/images/SelfTypeMetrics4.png" width="600">

   Enter other parameters and click the "ADD" button.

   <img src="https://raw.githubusercontent.com/wiki/ks888/LambStatus/images/SelfTypeMetrics5.png" width="600">

3. Run the script to send data points

   Click the "Preview" button of the metric you've just created.

   <img src="https://raw.githubusercontent.com/wiki/ks888/LambStatus/images/SelfTypeMetrics7.png" width="600">

   Click the link to the script in the "Preview" dialog.

   <img src="https://raw.githubusercontent.com/wiki/ks888/LambStatus/images/SelfTypeMetrics8.png" width="600">

   Copy and paste the script and run it on your local machine.

   <img src="https://raw.githubusercontent.com/wiki/ks888/LambStatus/images/SelfTypeMetrics9.png" width="600">

   (Tips: This script uses the `POST /v0/metrics/data` endpoint. See [the API documentation](https://github.com/ks888/LambStatus/wiki/LambStatus-API-v0#submit-data-points) for more details.)

   Click the "Preview" button of the metric again. If the graph shows the data points you've just sent, it works!

   <img src="https://raw.githubusercontent.com/wiki/ks888/LambStatus/images/SelfTypeMetrics10.png" width="600">
