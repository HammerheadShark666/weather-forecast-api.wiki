

## Workflow Triggers

There are 3 ways to trigger the workflow.

### 1) Pull Request

After pushing a branch to GitHub, create a Pull Request to merge the branch into main branch and trigger the workflow.
 
#### Create Pull Request

<img src="https://github.com/HammerheadShark666/weather-forecast-api/assets/103519731/7cadf8fe-ee76-4af0-9d0c-a8d2338285b4" width="50%"> 

#### Merge branch into main

<img src="https://github.com/HammerheadShark666/weather-forecast-api/assets/103519731/faba0560-3330-4d0e-a4e4-a06c08ef9d63" width="50%">

### 2) Change Code

In GitHub on the Code page, select main branch and make a change to a file, save and choose to merge the change into main branch to trigger workflow.

<img src="https://github.com/HammerheadShark666/weather-forecast-api/assets/103519731/7e2dd415-0368-4d12-8b45-50a16e09f95a" width="50%">

### 3) Run Workflow

Click on the workflow file and choose to run the workflow.

<img src="https://github.com/HammerheadShark666/weather-forecast-api/assets/103519731/13372651-79b8-4cdd-a1f4-7ef8470235a3" width="50%">

## First Workflow Run

The first time the workflow is run, during the deployment to the Azure Container Registry, the WebHook that links the Container Registry to 
the Service app is be created.

### Pre First Workflow Run
<img src="https://github.com/HammerheadShark666/weather-forecast-api/assets/103519731/b4f646f7-0f37-4396-81fc-772a973375fe" width="100%"> 

### Post First Workflow Run

<img src="https://github.com/HammerheadShark666/weather-forecast-api/assets/103519731/abe00aa0-fbb2-4e91-a0ec-4df1e6da6566" width="100%"> 

## Workflow Logs

The logs for the workflow deployment can be seen in the Service App Deployment Center Logs.

<img src="https://github.com/HammerheadShark666/weather-forecast-api/assets/103519731/31983877-00ec-4a6f-b954-b6abbb6e819f" width="100%"> 





 