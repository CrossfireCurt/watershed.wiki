Archival Data that is able to be consumed by Pump is:
* Made up of JSON records 
* Records are separated by newlines
* Each record contains a rawData and partitionKey field
* Can be compressed in GZIP
* Stored in an S3 Bucket which is configured in the [config.json](How-to-Use-Watershed#configuration-file)

--

A sample record looks like this:
```json
{"eventId": "717412-2016-01-01 06:18:05", "seller": "SuperZ", "kinesisStreamName": "purchaseStream", "price": 1.3, "timeCreated": "2016-01-01 06:18:05", "partitionKey": "717412-2016-01-01 06:18:05", "valid": true, "rawData": "{\"eventId\": \"717412-2016-01-01 06:18:05\", \"seller\": \"SuperZ\", \"kinesisStreamName\": \"purchaseStream\", \"price\": 1.3, \"timeCreated\": \"2016-01-01 06:18:05\", \"valid\": true, \"buyer\": \"Bob's Dogs\", \"productId\": \"S10\"}", "buyer": "Bob's Dogs", "productId": "S10"}
```

You will notice that the rawData field is a serialized form of the record without partitionKey in this case. That being said, the contents of rawData can be anything more or less than the data of the container. It is rawData which is at the end re-emitted to the stream.

We have developed a GZIP sample data package containing 1,337 records that can be queried through pump as soon as watershed is deployed. This archive is located at `watershed/resources/s3/sample_data/data.json.gz`.

To query this sample data, you can query with drill using the query.json POST endpoint.

Given that ports are correctly forwarded and the cluster is named watershed-appevent, you can execute the following curl:

```bash
curl -H "Content-Type: application/json" -X POST -d '{\
    "queryType": "SQL",\
    "query": "SELECT * FROM `watershed-appevent`.`sample_data`.* WHERE price>80"\
    }' http://localhost:8047/query.json
```

You can also run the same query in Pump:

```bash
python3 -m pump_client preview-job -q "SELECT * FROM `watershed-appevent`.`sample_data`.* WHERE price>80" -n 1
```
