# Submit a query

Issue a POST request to `/v2/statement`. Request must include `Content-Type` header set to `application/json`. `Accept` header must be set to `application/json`.

Request json structure:
```
{
    "session": {
        "user": "bob",
        "source": "cli",
        "clientInfo": "junk",
        "catalog": "tpch",
        "schema": "sf10",
        "timeZone": "UTC",
        "language": "en-US",
        "transactionId": "tx123",
        "properties": {
            "query_max_run_time": "30s",
            "hive.bucket_execution_enabled": "true"
        },
        "preparedStatements": {
            "abc": "data",
            "xyz": "data"
        }
    },
    "query": "SELECT 1"
}
```
Response json structure:
```
{
    "id": "query12345",
    "infoUri": "http://...",
    "nextUri": "http://...",
    "nextUriDone": true,
    "finalUri": "..send delete to.."
    "columns": [...],
    "dataUris": [...],
    "actions": {
        "setTransactionId": "tx123",
        "clearTransactionId": true,
        "setSessionProperties": {
            "query_max_run_time": "30s",
            "hive.bucket_execution_enabled": "true"
        },
        "clearSessionProperties": [
            "query_max_run_time",
            "hive.bucket_execution_enabled"
        ],
        "addPreparedStatements": {
            "abc": "data",
            "xyz": "data"
        },
        "deallocatePreparedStatements": [
            "abc",
            "xyz"
        ]
    }
}
```
Compared to v1 protocol new fields are "dataUris" and "actions".

# Get status

A client must follow `nextUri` link until it becomes unavailable. Status structure is the same as "response" structure described above. Note, that response will only contain status information and no data. Once `dataUris` filed is available the client needs to send `GET` requests to specified URLs.
When `nextUri` becomes unavailable the client must explicitly close the query by sending `DELETE` request to the last available `nextUri` link.

# Get data

When issuing `GET` request to data url the client must set `Accept` header to `application/json`. The structure of the data response is the following:

```
{
    "data": []
}
```
Next uri will be set in `X-Presto-Data-Next-Uri` header. The client must follow the next uri until it becomes unavailable.
Note, that no special handling is necessary to close data download. Once all data is downloaded next uri will point the client to a closing url which is protocol implementation detail.

# Usage in Presto CLI

In order to use v2 protocol in Presto the following config property needs to be set:
```
experimental.enable-client-protocol-v2=true
```
When launching CLI pass the following command line argument:
```
presto —protocol-version v2
```