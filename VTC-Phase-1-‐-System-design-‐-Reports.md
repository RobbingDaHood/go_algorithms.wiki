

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

# Aggregations and complex queries are out scoped 

We will just make lookups based on keys. 

If we need to support complex queries then we could make that available in another database for that purpose in the future. 

# There are no relation between reports from one file to one in another 

And in phase one there is only one report pr. file: But we want to make it possible to have more in the future. 

# Nosql/document based database seems to be optimal choice 

## Should the document database read directly from the message queue? 

If there is a good connector integration and the database is able to transform the event to a database operation (So that we decouple message schema and database internals): Then it would seem fine as long as the logic in the transformation is not "too complex". 






