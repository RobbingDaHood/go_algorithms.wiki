# General overview

No sharding 

```mermaid
graph TD
    ApiGateway --> FileAPI
    ApiGateway --> ReportAPI

    FileAPI[File Server] -->|Archives Files| ColdStorage[(Cold storage)]
    FileAPI[File Server] -->|Archives Files| HotStorage[(Hot storage)]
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
``` 