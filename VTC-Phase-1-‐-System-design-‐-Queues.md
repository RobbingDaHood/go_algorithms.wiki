# Requirements

## FileReadyForProcessQueue: fan-out with single-consumer per service 

The file server will push "new files"-events to the queue. At least one instance of each engine need to process the event. At least one instance of the ReportAPI need to process the event. 

## NewEngineResultQueue: fan-out with single-consumer per service

All the engines can push events on the queue. At least one instance of the ReportAPI need to process the event. 

# Observations

1. There are relative few engines so it is acceptable that the setup of queues around the engines are not dynamic when a new engine is added. 
1. Do we need guaranteed delivery? 
    1. If we do not then the report service likely need to send restart events to the `FileReadyForProcessQueue` after a while, if it did not recieve a result. Then that means that it needs to know the total range of engines etc. 
    1. There could be a performance gain on not needing to guarantee delivery. 

# Alternatives 

If the primary concern is high scalability then "Apache Kafka" and "Apache Pulsar" gets the highest recommendations. 

"FIND SOME DATA"

"Apache pulsar" is the new kid on the block while "Apache Kafka" is established and more mature. 


