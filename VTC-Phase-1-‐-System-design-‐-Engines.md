We are going to wrap each engine in docker images because it is the defacto standard and I know of no other mature alternative. 

# Should each container execute once pr. file or keep running in serial on multiple files? 

1. Once pr. file is simple
1. Once pr. file is a bit more secure: Because if one file puts the engine in a bad state, then it does not affect future runs. 
    1. This is a small risk and entirely on the stakeholder of the engine. 
    1. But imagine a competitor uploading a file that makes the engine return bad cases X amount of times? 
1. Multiple files have better performance: Because there likely is a significant upstart time of these engines. 
    1. It could also allow for the same engine to process multiple files in parallel: If it makes sense for the engine. 

We could make it possible for the stakeholder to decide how their engine behaves. 

# The containers need to shutdown after a preconfigured timeout.

To ensure any stability in the system then the engine need to shutdown after a timeout.

We need to communicate to the stakeholders what kind of resources the engine will run on and the timeout limit. 

# Can we let the stakeholders implement their own images? 

Virus total have 72 engines at this moment. Meaning that creating the images our self in collaboration with the stakeholder is viable. 

We could reduce the overhead by making some base docker images available that the stakeholder can extend and send to us. We still need to validate the image is not malicious. Maliciousness could be:
1. Being greedy with resources
1. Ignoring the timeouts 
1. Trying to access knowledge outside of the scope of the engine: It should only interact with file download and the two relevant queues. 
    1. This is tricky: Because the engine executes a program on a file, so it is trivial to hide some code that only gets executed when a specific file is analyzed. There can be a lot of tooling hidden in the program. 
    1. Maybe let each engine be analyzed by all the other engines first. 

If validating a image is malicious is more time consuming than implementing it our self, then that would decide the question. Developing an maintaining these base images makes sense no matter what option we choose. 

# What should the docker base images contain? 

## A function to handle next message

The author if the engine image need to decide when the image is ready to handle another file and where to put the file in the local system. This enables handling files in serial and parallel for the author. 

## A function to report the result of the engine run 

This will require the name of the file and the status of the file. 

It will:
1. Publish the result of the file
1. Mark the message of processing the file as done 
1. Delete the file from the local system 

## Timeouts 

There need to be a timeout from:
1. when the file is downloaded to a result is published. 
1. From the engine started to first download is requested. 
1. From download started to ended. 
1. From result publish until next file is requested. 

There will be different error messages based on what timed out. All timeouts will likely close down the container. 

## Be configurable with environment variables 

## Implemented for the supported OS's. 

The above requirements can be implemented in whatever language or setup best fits the OS. 

We could consider implementing some of the requirements in os agnostic technologies to reduce cost.

## For engines with very small functions to execute 

Then it could be good to implement a super lightweight base image for this purpose. Instead of spinning up a full OS. 