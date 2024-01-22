
In the Azure Web App page select Download Publish Profile.

<img src="https://github.com/HammerheadShark666/weather-forecast-api/assets/103519731/30863430-afe5-4ed2-9c92-a167f82a0413" width="50%"> 
<br/><br/>

Open the downloaded file and copy the contents.

In the GitHub, go to the Settings page for the repository.  Click on the Secrets and Variables menu option and then Actions.

Select New Repository Secret, name the secret AZURE_WEBAPP_PUBLISH_PROFILE and paste the workflow file contents into the secret textbox.

<img src="https://github.com/HammerheadShark666/weather-forecast-api/assets/103519731/b2100d22-1321-444f-b799-1776457bc131" width="50%">
<br/><br/>

In the git repository select Actions and click new workflow.

Select **Deploy a .NET core app to an Azure Web App**. workflow

<img src="https://github.com/HammerheadShark666/weather-forecast-api/assets/103519731/f1701bd3-8150-4a73-a7c6-2e67610c12d1" width="30%">  
<br/><br/>

This will generate a workflow file.  

In the env section set the AZURE_WEBAPP_NAME to the Azure Web App name and the DOTNET_VERSION to the version of .NET the Api is developed in.

<img src="https://github.com/HammerheadShark666/weather-forecast-api/assets/103519731/589d0cb4-72e0-4581-9f64-e95b0a7cdb30" width="50%"> 

Commit the changes.  This will trigger the workflow.
 