# General overview

## Alternative 1: Simple design

```mermaid
graph TD
    ApiGaveway --> FileAPI

    FileAPI[File Server] --> FileColdStorage[(Cold storage)]
    FileAPI[File Server] --> FileHotStorage[(Hot storage)]
    FileAPI[File Server] -->|publish| FileReadyForProcess-Fanout
    Engine1,2,..X -->|read file| FileAPI[File Server]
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

## Alternative 2: Reduce moving big files

Keep the reporting setup as is, but change the file/engine setup.

The general idea is: 
1. We need to load the file into memory somewhere to be able to get the SHA256 of the file. 
1. We also need the file being in memory for each of the engines. 
1. So instead of the `FileReadyForProcess`-message triggers separate docker engines that each need to get the file in memory. 
    1. Then the file server initiates docker in docker and startup each of the engine dockers: making the file already available in memory available to the engine dockers. 
    1. The engine dockers does not anything about where they are executed. 

So the file and engine setup would look something like this:
```mermaid
graph TD
    ApiGaveway --> FileAPI
    subgraph File Server Container
        FileAPI[File Server]
        FileAPI-->|Initiate| Engine1[Engine]
        FileAPI-->|Initiate| Engine2[Engine]
        FileAPI-->|Initiate| EngineX[Engine]
        subgraph Engine1Container
            Engine1
        end
        subgraph Engine2Container
            Engine2
        end
        subgraph EngineXContainer
            EngineX
        end
    end
    FileAPI --> FileColdStorage[(Cold storage)]
    FileAPI -->|publish| FileReadyForProcess-Fanout
    Engine1-->|publish| NewEngineResultQueue-Fanout
    Engine2-->|publish| NewEngineResultQueue-Fanout
    EngineX-->|publish| NewEngineResultQueue-Fanout
```

Considerations:
1. The file server: 
    1. responsibility is now much greater
    1. Is much more complex
    1. Uses more resources
    1. Is much longer living
1. If the file server container crashes or is stopped then no further engines will run. 

# Keys 

Use `SHA256` for unique id of the file and use the same for the report id. 

Reports will be prefixed the file `SHA256` and then the unique id of the report. 

`GET /files/{SHA256}/reports/{id_of_report}` 

The id is just a running integer on when it were created. 


