## Problem Statement : 
As we delved deeper into the functionality of the [apache-mft](https://github.com/apache/airavata-mft) architecture , we quickly understood that it can be extended to a multitude of other file sharing services.
As of now , [apache-mft](https://github.com/apache/airavata-mft) supports only SCP communication , we would like to expand its support to cloud storage services.


## Implementation : 
### Step 1 : 
 - In depth understanding of the APIs and underlying technology behind different cloud storage platforms.
 - Setting up MFT on the local machine and understand its implementation and its working.
### Step 2 : 
 - Choosing the cloud platform with a good support for streaming input-output data.
 - Create a custom python API client that can expose the MFT server, for further implementation extension.
### Step 3 : 
 - Create a working version of the file transfer using the current configuration of the secret service.
 - Thoroughly test our implementation.
 - Deploy our working setup on kubernetes. 
### Step 4 : 
 - If time permits, we would like to replace the current configuration of the secret service to work with the 
   custos api.

## Technologies to be Utilized : 
 - python 
 - java 
 - google drive api

## Thread for discussion : 
 - https://lists.apache.org/thread.html/r700b3b2a93d51909f3667aaa15689bc6bac2f63d114c567caea4e0a9%40%3Cdev.airavata.apache.org%3E


