
The workflow file carries out all the instructions necessary to push the project to the Azure Container Registry.

If any of the steps fail then the workflow fails and the project won't be deployed to Azure.

## Workflow sections

## On

The on section defines when the work flow will be executed, in this case it will be executed when a push is made to the main branch.

    on:
      push:
         branches: [ "main" ]

## Jobs

The jobs section contains the initialisation section and then the steps the that are taken to deploy the project to the Container Registry.

In this case the Api is set to run on the latest version of unbuntu and is set to be the production environment.

    jobs:
      docker_build_push_acr:
        name: 'Docker Build and Push to ACR'
        runs-on: ubuntu-latest
        environment: production
    
    steps:

## Steps

The following steps are carried out.

### Checkout the repository to the GitHub Actions runner
      - name: Checkout
        uses: actions/checkout@v4   

This step checks out the code from the repository so the workflow can use it.

<img src="https://github.com/HammerheadShark666/weather-forecast-api/assets/103519731/cb23aa2c-7ca2-49d6-9393-066a2bf507a0" width="70%"> 

### Run unit tests
      - name: Unit Tests
        run: dotnet test WeatherForecast.Test/WeatherForecast.Test.csproj --logger "console;verbosity=detailed"

This step runs the unit tests project. 

<img src="https://github.com/HammerheadShark666/weather-forecast-api/assets/103519731/07c3f3ae-cbf1-4f6a-bd67-1cecd9032b48" width="70%">

### Compose Docker file
      - name: Compose Docker file and test container running
        id: run-test-cases
        run: |         
         docker-compose -f "docker-compose.yml" up -d   

This step runs the docker container allow the project to run and be accessed. 
 
<img src="https://github.com/HammerheadShark666/weather-forecast-api/assets/103519731/4b3c6b8d-b93d-4e78-ae73-736cc8dd9332" width="70%">

### Netstat
      - name: Netstat
        run: |
         netstat -tulpn 

This steps runs netstat to show network status and protocol data.

<img src="https://github.com/HammerheadShark666/weather-forecast-api/assets/103519731/a98cd76f-f49b-41b2-b4b5-6d9808a6094b" width="70%">
 

### Docker ps
      - name: Docker ps
        run: |
         docker ps

This step shows a list of running Docker containers.

<img src="https://github.com/HammerheadShark666/weather-forecast-api/assets/103519731/5f9190ee-fd41-40ba-824d-407fca575743" width="70%">

### Test Container Running
      - name: Test container running
        run: |
         sleep 10s       
         curl -v http://0.0.0.0:8080/api/v1/weather-forecast/5-day 

This step runs curl command against the containerized app url to see if it is working.

<img src="https://github.com/HammerheadShark666/weather-forecast-api/assets/103519731/e20a6915-0f9e-4c4c-8d7d-2224489c0236" width="70%">

### Install the newman command line utility
      - name: Install newman
        run: |
         npm install -g newman

This step install the newman, which is used to run Postman integration test against the running project.

<img src="https://github.com/HammerheadShark666/weather-forecast-api/assets/103519731/a31cb10a-827b-4f17-8121-aabe35135c9e" width="70%">

### Run newman postman collection tests
      - name: run postman collection tests on newman
        run: |            
          newman run ./PostmanCollections/weather-forecast-api.json -e ./PostmanCollections/weather-forecast-api-env.json

This step runs the Postman collection file that is in the repository from the newman app, passing in the environment file.

<img src="https://github.com/HammerheadShark666/weather-forecast-api/assets/103519731/c3f312a1-d179-4be6-9731-528fcb5e1935" width="70%">
<img src="https://github.com/HammerheadShark666/weather-forecast-api/assets/103519731/6085e419-3ece-4387-b639-57d0fb34a286" width="70%"> 
 
### Azure Registary Docker login
      - name: 'Azure Docker Login'
        uses: azure/docker-login@v1
        with:
          login-server: ${{ secrets.REGISTRY_LOGIN_SERVER }}
          username: ${{ secrets.REGISTRY_USERNAME }}
          password: ${{ secrets.REGISTRY_PASSWORD }}

This step logs into the Azure Container Registry.

<img src="https://github.com/HammerheadShark666/weather-forecast-api/assets/103519731/1b8a9c77-808b-43a2-b4dd-eeeffe8bab81" width="50%">

### Push Docker container to Azure Container Registry
      - name: Build the frontend image and push it to ACR
        uses: docker/build-push-action@v5
        with:
          push: true
          tags: ${{ secrets.REGISTRY_LOGIN_SERVER }}/weatherforecastapidemo:latest
          context: ./WeatherForecast.Api
          file: WeatherForecast.Api/Dockerfile

This step builds and pushes the project to the Azure Container Registry repository.

The tags property contains:

    tags: ${{ secrets.REGISTRY_LOGIN_SERVER }}/weatherforecastapidemo:latest

This tag contains the Azure Container Registry Server, the container name and a 'latest' tag.  The 'latest' tag is also the tag in the 
app service tag.  The 'latest' tag is used to connect the repository Container Registry to the Service App via the WebHook.

<img src="https://github.com/HammerheadShark666/weather-forecast-api/assets/103519731/0841bd61-4729-4f09-9c34-756540507dd3" width="70%">

### Stop Docker containers
      - name: Stop containers
        if: always()
        run: docker-compose -f "docker-compose.yml" down

This step stops the running Docker container.

<img src="https://github.com/HammerheadShark666/weather-forecast-api/assets/103519731/c7300fc1-4585-4888-982d-28c8ea32ba76" width="50%">

### Complete Workflow Run

<img src="https://github.com/HammerheadShark666/weather-forecast-api/assets/103519731/24246f99-067f-4753-85b0-e7857503db17" width="70%">


