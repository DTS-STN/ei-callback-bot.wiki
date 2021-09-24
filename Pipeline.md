# Summary
The project uses TeamCity as the deployment server to do build and deployment. it uses GitHub Actions to do unit testing and integration testing, linting, etc.
This is because we need to follow the department requirement.

# Pipeline Steps

- when a developer creates a PR. It will trigger GitHub actions to linting and testing the change.
- Also TeamCity server will trigger the build processes
- TC will build and push docker image to ACR( Azure Container Registry)
- TC then will use the Helm tool to deploy the docker to the K8S cluster

so when deployment is done. the user can visit this URL https://dts-oas-callback-bot-main.bdm-dev.dts-stn.com/

The pipeline also supports feature branch deployment. so the way it will work is if you want a branch to deploy to the cloud prefix it with feature- ex feature-branchname... Teamcity will auto-deploy it to dts-oas-callback-bot-<branchName>.bdm-dev.dts-stn.com/

Then the developer can go to [dashboard](https://traefik-dev.bdm-dev.dts-stn.com/dashboard/) website to check the status of their deployment.
