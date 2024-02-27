### Create Azure Web App

In Azure go on to App Services page and select Create.  Fill in the fields and create the Web App.

<img src="https://github.com/HammerheadShark666/weather-forecast-api/assets/103519731/8b4256f0-4979-42bd-877f-8b90e3a071eb" width="50%">


### Set Environment Variables

Go to the created Web App page and select the Environment Variables blade.

Add the following variables to App Settings:

* DOCKER_REGISTRY_SERVER_URL
* DOCKER_REGISTRY_SERVER_USERNAME
* DOCKER_REGISTRY_SERVER_PASSWORD
* WEBSITES_PORT

<img src="https://github.com/HammerheadShark666/weather-forecast-api/assets/103519731/abeeb5a1-8aba-48fb-93bf-5b65e507805f" width="50%"> 

For the Docker variables add the server name, username and password that where created in the Container Registry.

For the WEBSITES_PORT variable, set it to the port that was declared in the docker-compose.yml file in the GitHub repository, in this case it was 8080.

### Set Deployment Center

The image is the name of the repository in the Container Registry.

<img src="https://github.com/HammerheadShark666/weather-forecast-api/assets/103519731/df758627-655d-4519-9111-6dcdd43ea801" width="75%">
