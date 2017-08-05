This page explains how to use "Self" type metrics.

## What is it?

"Self" type metrics is one of metrics types, like "CloudWatch" type. Unlike other metrics types, the data points of "Self" type metrics are not automatically collected and you need to submit them via LambStatus API.

This type would be helpful if you're using your own monitoring system or LambStatus does not support your monitoring service yet.

## Usage

1. Create an API key

   The LambStatus API calls require an API key in the call header. To create it, visit the "Settings" page at first.

   There is a list of API keys. If you already have one, you don't need to create it. If not, click the "+" icon and then click the "SAVE" button.

2. Create a metric

   Next, create a "Self" type metric. Visit the "Metrics" page at first.

   Click the "+ Metric" button.

   Choose the "Self" option.

   Enter other parameters and click the "ADD" button.

3. Run the script to send data points

   Click the "Preview" button of the metric you've just created.

   Click the link to the script at the bottom of the "Preview" dialog.

   Copy the script and run it on your local machine.

   Tips: This script uses the `POST /v0/metrics/data` endpoint. See [the API documentation](https://github.com/ks888/LambStatus/wiki/LambStatus-API-v0#submit-data-points) for more details.

   Click the "Preview" button of the metric again. If the graph shows the data points you've just sent, it works!

