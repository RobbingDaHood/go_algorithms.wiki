# General overview

```mermaid
graph TD
    ApiGaveway --> FileAPI

    FileAPI[File Server] --> FileColdStorage[(Cold storage)]
    FileAPI[File Server] --> FileHotStorage[(Hot storage)]
    FileAPI[File Server] -->|publish| FileReadyForProcess-Fanout
``` 

```mermaid
graph TD
    Engine1,2,..X -->|subscribe| FileReadyForProcess-Fanout
    Engine1,2,..X -->|publish| NewEngineResultQueue-Fanout
    Engine1,2,..X -->|read file| FileAPI[File Server]
``` 

```mermaid
graph TD
    ApiGaveway --> ReportAPI
    ReportAPI -->|subscribe| FileReadyForProcess-Fanout
    ReportAPI -->|subscribe| NewEngineResultQueue-Fanout
    ReportAPI[Report Api] -->|Archives Files| ReportDatabase[(ReportDatabase)]
``` 


# Keys 

Use `SHA256` for unique id of the file and use the same for the report id. 

Reports will be prefixed the file `SHA256` and then the unique id of the report. 

`GET /files/{SHA256}/reports/{id_of_report}` 

The id is just a running integer on when it were created. 


