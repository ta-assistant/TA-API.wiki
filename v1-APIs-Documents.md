# v1 APIs Documents

This page contain the documents of v1 TA APIs

## Definition
<ol>
    <li id="apiKey"> <b>ApiKey</b> is the key that user generated from the TA Website. It is needed when the user want to access the TA online environment.</li>
    <li id="item2">This is another numbered item</li>
</ol>


## Basic Connection
In order to connect to TA APIs. **You will need to specify the [`ApiKey`](#apiKey)** in the request headers property named **`Authorization`** and set the `Content-Type` of your request to be `application/json` since _**we accept only request with the JSON Body**_

```bash
$ curl -v -X POST {PREFIX}/v1/getWorkDraft \
   -H 'Authorization: ApiKey' \
   -H 'Content-Type: application/json' \
   -d '....'
```