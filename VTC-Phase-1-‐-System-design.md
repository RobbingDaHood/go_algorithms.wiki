# General overview

No sharding 

```mermaid
graph TD
    ApiGaveway --> FileAPI
    ApiGaveway --> ReportAPI

    FileAPI[File Server] --> FileColdStorage[(Cold storage)]
    FileAPI[File Server] --> FileHotStorage[(Hot storage)]
    FileAPI[File Server] -->|publish| NewFileQueue-Fanout

    NewFileQueue-Fanout --> ReportAPI

    NewFileQueue-Fanout -->|subscribe| Engine1
    NewFileQueue-Fanout -->|subscribe| Engine2
    NewFileQueue-Fanout -->|subscribe| EngineX

    Engine1 -->|publish| NewEngineResultQueue-Fanout
    Engine2 -->|publish| NewEngineResultQueue-Fanout
    EngineX -->|publish| NewEngineResultQueue-Fanout

    NewEngineResultQueue-Fanout -->|subscribe| ReportAPI
    NewEngineResultQueue-Fanout -->|subscribe| ReportAPI
    NewEngineResultQueue-Fanout -->|subscribe| ReportAPI

    ReportAPI[Report Api] -->|Archives Files| ReportDatabase[(ReportDatabase)]
``` 


# Keys 

Use `SHA256` for unique id of the file and use the same for the report id. 

