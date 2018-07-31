# **The Wally way to Development and Operations** #

# Methodologies for Development and Delivery of Wally API
This document defines the methodologies applied to the development and the operations envolved in a delivery for the Wally API project.

# Development
On the development realm we should adopt any Agile interaction philosophy so that we achieve the early deliveries approach together with a solid stack of tools and policies for :

# Coding
* We suggest the usage of IntelliJ but any editor is acceptable , including Vi for those who loves it.
* We are using Bitbucket for source control and issues tracking.
* New features as well as Bug fixes should be done in separate branches and after commiting them a PR (i.e. Pull Request) should be opened selecting a revisor.
* Merges to MASTER should be done with at least ONE approval.
* Documentation for the code should be done in the code itself except for the REST APIs that should follow APIDOCs format.
* This is a NodeJS project and the code conventions should follow the ones already in place.
* A docker image is present at Docker Hub and can be run by doing bin/docker.run from the root Wally sources directory.

# Testing
* There is a staging environment that includes a database and a server that should be used for integration testings.
* We are currently not doing ANY policy of TDD and this should be evolved to a more adequate scenario asap. (PLEASE HELP)

# Delivery
On the Delivery realm we are basically push Docker images to Hyper.sh for now. From the continuous Integration point of view we are currently using Circle CI.

# Continuous Integration :
* A "wally stager" user on Bitbucket (READ ONLY permissions) that will be responsible for configuring Circle CI with an automatic testing routine. (TODO)

# Deployment
* For PRODUCTION and also STAGING deployments there is a shell scripts for manual deployment (i.e. bin/docker.deploy and bin/docker.stage respectively). The access_keys required for the proper deployment in * Hyper should be kept secret and passed as arguments for the scripts.
* A "wally deployer" account should be configured for BitBucket (READ ONLY permissions) , Docker HUB (for the Wally API Docker Image) , Hyper for managing the Docker containers and Circle CI for continuous deployment.
* The stating-trunk branches should be created from the staging branch everytime a STAGING deployment is necessary. After testing on STAGING the Deployment manager should merge the staging-trunk tested branch to the master branch.
* The production-trunk branches should be created for release of a new version of the Wally API. A PR should be opened by the Release manager to the created release branch.
* Circle CI will automatically deploy both STAGING and PRODUCTION containers on Hyper.