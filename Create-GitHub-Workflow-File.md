
The workflow file carries out all the instructions necessary to push the project to the Azure Container Registry.

If any of the steps fail then the workflow fails and the project won't be deployed to Azure.

# Workflow sections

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

<img src="https://github.com/HammerheadShark666/weather-forecast-api/assets/103519731/cb23aa2c-7ca2-49d6-9393-066a2bf507a0" width="60%"> 

### Run unit tests
      - name: Unit Tests
        run: dotnet test WeatherForecast.Test/WeatherForecast.Test.csproj --logger "console;verbosity=detailed"

This step runs the unit tests project. 

<img src="https://github.com/HammerheadShark666/weather-forecast-api/assets/103519731/07c3f3ae-cbf1-4f6a-bd67-1cecd9032b48" width="60%">

### Compose Docker file
      - name: Compose Docker file and test container running
        id: run-test-cases
        run: |         
         docker-compose -f "docker-compose.yml" up -d   

This step runs the docker container allow the project to run and be accessed. 
 
<img src="https://github.com/HammerheadShark666/weather-forecast-api/assets/103519731/4b3c6b8d-b93d-4e78-ae73-736cc8dd9332" width="60%">

### Netstat
      - name: Netstat
        run: |
         netstat -tulpn 

This steps runs netstat to show network status and protocol data.

<img src="https://github.com/HammerheadShark666/weather-forecast-api/assets/103519731/a98cd76f-f49b-41b2-b4b5-6d9808a6094b" width="60%">
 

### Docker ps
      - name: Docker ps
        run: |
         docker ps

This step shows a list of running Docker containers.

### Test Container Running
      - name: Test container running
        run: |
         sleep 10s       
         curl -v http://0.0.0.0:8080/api/v1/weather-forecast/5-day 

This step runs curl command against the containerized app url to see if it is working.

### Install the newman command line utility
      - name: Install newman
        run: |
         npm install -g newman

This step install the newman, which is used to run Postman integration test against the running project.

### Run newman postman collection tests
      - name: run postman collection tests on newman
        run: |            
          newman run ./PostmanCollections/weather-forecast-api.json -e ./PostmanCollections/weather-forecast-api-env.json

This step runs the Postman collection file that is in the repository from the newman app, passing in the environment file.

### Azure Registary Docker login
      - name: 'Azure Docker Login'
        uses: azure/docker-login@v1
        with:
          login-server: ${{ secrets.REGISTRY_LOGIN_SERVER }}
          username: ${{ secrets.REGISTRY_USERNAME }}
          password: ${{ secrets.REGISTRY_PASSWORD }}

This step logs into the Azure Container Registry.

### Push Docker container to Azure Container Registry
      - name: Build the frontend image and push it to ACR
        uses: docker/build-push-action@v5
        with:
          push: true
          tags: ${{ secrets.REGISTRY_LOGIN_SERVER }}/weatherforecastapidemo:latest
          context: ./WeatherForecast.Api
          file: WeatherForecast.Api/Dockerfile

This step pushes the project to the Azure Container Registry repository.

### Stop Docker containers
      - name: Stop containers
        if: always()
        run: docker-compose -f "docker-compose.yml" down

This step stops the running Docker container.

## Complete Workflow file.

    name: docker_build_push_acr
 
    on:
      push:
         branches: [ "main" ]

    jobs:
      docker_build_push_acr:
        name: 'Docker Build and Push to ACR'
        runs-on: ubuntu-latest
        environment: production
    
    steps:
      # Checkout the repository to the GitHub Actions runner
      - name: Checkout
        uses: actions/checkout@v4   

      # Run unit tests
      - name: Unit Tests
        run: dotnet test WeatherForecast.Test/WeatherForecast.Test.csproj --logger "console;verbosity=detailed"

      # Compose Docker file
      - name: Compose Docker file and test container running
        id: run-test-cases
        run: |         
         docker-compose -f "docker-compose.yml" up -d   
         
      # Netstat
      - name: Netstat
        run: |
         netstat -tulpn 

      # Docker ps
      - name: Docker ps
        run: |
         docker ps
         
      # Test Container Running
      - name: Test container running
        run: |
         sleep 10s       
         curl -v http://0.0.0.0:8080/api/v1/weather-forecast/5-day 
         
      # Install the newman command line utility
      - name: Install newman
        run: |
         npm install -g newman

      # Run newman postman collection tests
      - name: run postman collection tests on newman
        run: |            
          newman run ./PostmanCollections/weather-forecast-api.json -e ./PostmanCollections/weather-forecast-api-env.json

      # Azure Registary Docker login
      - name: 'Azure Docker Login'
        uses: azure/docker-login@v1
        with:
          login-server: ${{ secrets.REGISTRY_LOGIN_SERVER }}
          username: ${{ secrets.REGISTRY_USERNAME }}
          password: ${{ secrets.REGISTRY_PASSWORD }}

      # Push Docker container to Azure Container Registary
      - name: Build the frontend image and push it to ACR
        uses: docker/build-push-action@v5
        with:
          push: true
          tags: ${{ secrets.REGISTRY_LOGIN_SERVER }}/weatherforecastapidemo:latest
          context: ./WeatherForecast.Api
          file: WeatherForecast.Api/Dockerfile
    
      # Stop Docker containers
      - name: Stop containers
        if: always()
        run: docker-compose -f "docker-compose.yml" down