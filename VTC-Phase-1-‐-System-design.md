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
    ApiGaveway --> GetReportService
    GetReportService --> ReportDatabase[(ReportDatabase)]
    UpserReportService -->|subscribe| FileReadyForProcess-Fanout
    UpserReportService -->|subscribe| NewEngineResultQueue-Fanout
    UpserReportService -->|Archives Files| ReportDatabase[(ReportDatabase)]
``` 

# Design mentalities

## Minimalistic approach 

Example: 
1. If the file storage system allows a rest interface 
1. If the file storage system can publish events
1. If we have a API gateway where we can define access from the outside
1. Do we then need a service in front of the file storage system? 

If we do not have the service: Then there is one less part of the system to maintain and develop. 

We can still in the future add a service in front of the file storage system if needed. We can limit the access to the file storage system from internal sources through the loadbalancer in front of the file storage system. 

# Keys 

Use `SHA256` for unique id of the file and use the same for the report id. 

Reports will be prefixed the file `SHA256` and then the unique id of the report. 

`GET /files/{SHA256}/reports/{id_of_report}` 

The id is just a running integer on when it were created. 


