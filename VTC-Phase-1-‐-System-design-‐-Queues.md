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


## Minio: Bucket notifications

1. Kafka: https://min.io/docs/minio/linux/administration/monitoring/publish-events-to-kafka.html
1. Not on Pulsar. 
    1. Supported message systems: https://min.io/docs/minio/linux/administration/monitoring/bucket-notifications.html 

## Support: fan-out with single-consumer per service

### Kafka

https://codingharbour.com/apache-kafka/what-is-a-consumer-group-in-kafka/

1. Define partitions of the topic, define consumer groups (by group ids). 
1. Danger: If less partitions in the topic than consumers in the consumer group, then the leftover consumers are idle. 
1. Because each partition is dedicated to one consumer, then the events in the partition is read in order. 
1. Kafka stores the partition `__consumer_offsets` 


## Retry letter and dead letter queues 