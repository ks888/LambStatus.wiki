This is the API documentation of the LambStatus API v0. The API is still experimental and likely to change. See the [change log](https://github.com/ks888/LambStatus/blob/master/CHANGELOG.md) to check the recent changes.

## Authentication

The API calls require an API key in the call header. To get a key, visit the "Settings" page at first. There should be one or more API keys.

If there is no key, create a new one by clicking the "+" icon and then the "SAVE" button.

Pass your API key in a `x-api-key` header. Here is the curl example:

`curl -H 'x-api-key: mxtk2dgnHA1eiY33EL1MI5PUPKrwJvlD3XdW3t3O' https://gytm4qzbx9.execute-api.eu-central-1.amazonaws.com/prod/v0/metrics/data`

## Rate limiting

Each API token is limited to 10 requests / second.

## Metrics

### Submit data for "Self" type metrics
