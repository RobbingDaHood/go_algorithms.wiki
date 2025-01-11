# Engine 

# How many resources does the engines need? 

## What is the running time of a engine? 

Can we define a sane timeout time. 

# Do we need to support re-running all engines on the same file
Yes, in the long run, but maybe not in phase 1. 

Being able to reevaluate the result of different engines are valuable. 

Brainstorming the idea:
1. The report knows when the engines have been updated and limits re-runs to after an update. 
    1. We store the hashes of the engines in central location. 
    1. The report stores these hashes at a re-run. 
1. Republish the "File is ready for processing"-event. 

## Do we need to support re-running subset of engines on the same file

Should be trivial to expand the "File is ready for processing"-event with a list of relevant engines. 

Out-scoped of phase 1. 

# Reports

# Reports are available as soon as the file is uploaded

But will be filled out as results show up. 

# Reports a immutable after the last engine result is received 
OR expected to be received. If they do not arrive in time then they can be marked as "Timed out". 

# Estimated time before the report is complete 

# Estimated response time of a report 