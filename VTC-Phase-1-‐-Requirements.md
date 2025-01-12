# Included 
1. [ ] Anyone can upload a file
1. [ ] Files are stored indefinitely 
1. [ ] Create a estimate on disk needed to support storing the files
    1. 100K to 1G bytes
    1. Millions of users pr day
1. [ ] Create a report when a file is uploaded
1. [ ] Report can be viewed by all users after creation
1. [ ] Report contains at minimum the following fields
    1. File name 
    1. File hash 
    1. File size 
    1. Date of uploading the file
1. [ ] Return the report id to the uploader of the file
1. [ ] Execute all engines on the file when it is uploaded 
1. [ ] Implement a configurable timeout on the engines
1. [ ] Each engine publish their result as either
    1. Invalid file
    1. Undetected
    1. Malicious 
    1. Timed out
1. [ ] Report subscribe to engine results and presents the result in the report: at minimum the following fields pr. result:
    1. Engine name
    1. Engine result
1. [ ] Engines support Windows, MacOS and Ubuntu. 
1. [ ] It should be as easy for the "stakeholder" of the engine to implement the engine setup them-self. 
    1. It should not compromise the stability nor security of the system. 
1. [ ] We only run the newest version of each engine 
1. [ ] Create a estimate on resources needed to support the engines 
1. [ ] Create a estimate on expected time between uploading of the file to the report is complete with all engine results 
1. [ ] Pick technologies that avoid vendor lock-in
1. [ ] Setup surveillance of the system so the following is transparent
    1. Performance
    1. Errors 
    1. Load

# Bonus 

If there is more time in the phase or it is trivial to implement:

1. [ ] create user
1. [ ] login user
1. [ ] link reports to the user 

# Excluded

1. Postponed to later phase
    1. Owner of the report can delete the file and report
    1. Admin can delete the file and report
    1. Rerun all engines on a file that had already been analysed
    1. Privileged users can get more resources for engines with higher priority
    1. Community phase: Comment report, tag reports
    1. Aggregate reports phase: Search reports by tag, get statistics on all reports etc. 
    1. Aggregate engine results phase: As owner of engine or admin see performance of the engine. Like reporting on false positives/negatives (compared to other engines), timeouts etc. 
1. Likely never implemented
    1. Storing and executing past versions of engines for comparison. 