### Create Azure Container Repository

In Azure go to Container registries page and select create.  Enter fields and create the container registry.

<img src="https://github.com/HammerheadShark666/weather-forecast-api/assets/103519731/8c521914-b138-4c97-9a19-325b4f907112" width="50%">

### Get container access keys

Go to the container that was created and to the Access Keys blade.  Make a copy of the server, username and first password.

<img src="https://github.com/HammerheadShark666/weather-forecast-api/assets/103519731/96bb1185-17d0-4dc6-acf2-15c7dfa9d70d" width="50%">

### Create repository secrets to access container registry.

In the GitHub repository go into Settings/Secrets and Variables/Actions.
 
Add the following Repository Secrets, putting in the the server, username and first password that was copied from the Container Registry Access Keys.

* REGISTRY_LOGIN_SERVER 
* REGISTRY_PASSWORD 
* REGISTRY_USERNAME

<img src="https://github.com/HammerheadShark666/weather-forecast-api/assets/103519731/a61d0c1f-7fd1-42fa-b1d2-fd79f9d2b513" width="50%">


 