This page explains how to use "Self" metrics type.

## What is it?

"Self" metrics type is one of metrics type, like "CloudWatch" type. Unlike other metrics types, LambStatus does not automatically collect data points and you need to submit data points via LambStatus API.

This type would be helpful if you're monitoring your system by yourself or LambStatus does not support your monitoring service yet.

## Usage

1. Create an API key

   The LambStatus API calls require an API key in the call header. To create it, visit the "Settings" page at first.

   There is a list of API keys. If you already have one, you don't need to create it. If not, click the "+" icon and then click the "SAVE" button.

2. Create a metric

   Next, create a "self"-type metric. Visit the "Metrics" page at first.

   Click the "+ Metric" button.

   Choose the "Self" option.

   Enter other parameters as you like, and click the "ADD" button.

3. Send data points

   Here is the code snippet in Python to send data points. Replace `<your API key>` and `<your metric ID>` with the appropriate value.

   ```
   ```

   This code snippet uses the `POST /v0/metrics/data` API. See the API documentation for more details.
