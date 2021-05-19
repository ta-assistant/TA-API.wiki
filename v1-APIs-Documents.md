# v1 APIs Documents

This page contain the documents of v1 TA APIs

## Definition
<ol>
    <li id="apiKey"> <b>ApiKey</b> is the key that user generated from the TA Website. It is needed when the user want to access the TA online environment.</li>
    <li id="workDraft"> <b>WorkDraft</b> is the scoring draft for the TA to grade the work. It's used to store the score report table draft.
    <li id="workId"> <b>WorkId</b> is the ID of the work. It's used to identify the work in the TA online services

</ol>


## Basic Connection
In order to connect to TA APIs. **You will need to specify the [`ApiKey`](#apiKey)** in the request headers property named **`Authorization`** and set the `Content-Type` of your request to be `application/json` since _**we accept only request with the JSON Body**_

```bash
$ curl -v -X POST {PREFIX}/v1/getWorkDraft \
   -H 'Authorization: ApiKey' \
   -H 'Content-Type: application/json' \
   -d '....'
```

## APIs List
This is the available APIs list

<details>
  <summary><b>/v1/getWorkDraft/</b></summary>
  
  ### Get Work Draft API
This API will return the [`workDraft`](#workDraft) related to the [`workId`](#workId) in the request

Example Request:
```bash
$ curl -v -X POST {PREFIX}/v1/getWorkDraft \
     -H 'Authorization: ApiKey' \
     -H 'Content-Type: application/json' \
     -d '{
          'workId': "testWork"
     }'
```

Response:
```JSON
{
    "statusCode": 200,
    "message": "Success",
    "requestId": "1621428876551-7h3",
    "workDraft": {
        "outputDraft": [
            "a",
            "b",
            "score1"
        ],
        "zipFileDraft": "{a}_{b}.zip"
    }
}
```
</details>
