# Observations

1. Engine results are never overwritten. 
1. Report metadata is never overwritten. 
1. We can expect the last valid engine result within a predicted amount of time:
    1. The report is created after the file is uploaded and at that time the engines start. 
    1. The engines have well defined timeouts.  
    1. The latency in the system is unknown but should have a small upper bound. 
    1. The only real unknown is the risk of a backlog building before the engines.
        1. So we likely need to experiment and adjust when live. 

# Reports are immutable after a predictable amount of time 

Before this point then expect changes every second. After that point expect the result to be immutable. 

The use of `Cache-Control` and `Expires` can increase the chance that caches are utilized. They are respected by default in NGINX. 

# Eventual consistency is acceptable 

TBD

# Aggregations and complex queries are out scoped 

We will just make lookups based on keys. 

If we need to support complex queries then we could make that available in another database for that purpose in the future. 

# There are no relation between reports from one file to one in another 

And in phase one there is only one report pr. file: But we want to make it possible to have more in the future. 

# Nosql/document based database seems to be optimal choice 

## Some sample queries

### Upsert engine results

Something like: 
```
db.files.updateOne(
  { "_id": 123 }, // File id 
  [
    {
      $set: {
        "reports": {
          $ifNull: ["$reports", []] 
        }
      }
    },
    {
      $set: {
        "reports.0.engines.NAME_OF_ENGINE": { // Because reruns of engines are disabled then we can hardcode to 0
          result: "ENUM_RESULT" // There is only planned one message with one result, so it should be safe to upsert engine result
        }
      }
    }
  ],
  { upsert: true } 
);
```

### Upsert file metadata

Something like: 
```
db.files.updateOne(
  { "_id": 123 }, // File id 
  {
    $set: {
      "file_metadata.filename": "NAME_OF_FILE",
      "file_metadata.SHA256": "SHA256"
    }
  },
  { upsert: true }
);
```

### Get file 

```
db.files.findOne({ "_id": X });
``` 

The file contains the metadata and that seems to be needed in the frontend, but in the case that a single reports data is sufficient then something like this is fine: 
```
db.files.findOne(
  { "_id": X },
  { "reports.1": 1 }
);
``` 

## Should the document database read directly from the message queue?

Motivation: Simpler setup is cheaper to maintain, if there are no costly drawbacks.  

1. Connectors/Sinks to pulsar: MongoDB and elasticsearch are officially supported with "Pulsar sink connector". 
    1. The connector is defined on the message system side: So it leaks knowledge about specific consumers into the message system. 
1. Single Message Transforms: To decouple message schema and database internals
    1. The official "pulsar connector" does not support "Single message transformations" 
    1. Pulsar Functions are an alternative, but that leaks even more database internals to the message system
    1. Use "Elasticsearch Ingest Pipelines": Define a "Elasticsearch Ingest Pipelines" to transform the message content to a document, as needed. Then get "Pulsar sink connector" to call the ingest pipeline. 
        1. Even though it does work, then:
            1. It does not seem like we need the default indexes of "elasticsearch" on documents. 
            1. It still leaks database internals to the message system 

## It is likely better to decouple database from the message system 

The operation is very simple:
1. Read message 
1. Transform message to mongodb query as above
1. Call mongodb 
1. The message and request sizes are very small 

This can be satisfied by many kinds of cloud agnostic solutions: So pick one that:
1. Has a good spinup time
1. Have a great throughput 
1. Clearly communicates how simple this setup is 

Examples could be:
1. Lambdas 
1. A simple standalone service

## Setup the mongodb instance for write heavy operations 

TBD

