The project uses TeamCity as the deployment server to do build and deployment. it uses GitHub Actions to do unit testing and integration testing, linting, etc.




so the way it will work is if you want a branch to deploy to the cloud prefix it with feature- ex feature-branchname... Teamcity will auto deploy it to dts-oas-callback-bot-<branchName>.bdm-dev.dts-stn.com/