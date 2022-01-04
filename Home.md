# K8s Operator
The k8s OpenSearch Operator is composed of multiple entities, all deployed on kubernetes, allowing for automating the deployment, provisioning, management, and orchestration of OpenSearch clusters.

# The operator entities are divided into the following categories:
- Operator manager
- Long running services
- Operators (Controller)
- On demand workers services

# The operator manager responsibilities
1. Load and maintains the long running services according to the installation config. 
2. Listen to API requests for operations need to be done on both cluster/s and kubernetes.
3. Provide status from operations executed by it.  

# Long running services
1. Initiated by the operator manager and will remain up as long the operator is up. 
2. Responsible for executing its logic every scheduling threshold.
3. Update its status to be used by the operator manager.

# Operators (controllers)
1. Initiated by the operator manager upon request.
2. Loading a worker service for executing app logic.
3. At the end of the operation the operator manager will stop the operator.  

# On demand worker service
1. Initiated by the operator (controller).
2. Executes its operation and update the CRD related to it. 

Most interactions with the operator will be performed through the operator manager.
This can be done in 2 ways:
1. Updating its yaml files and CRD. 
2. Sending API request.

- On both cases the operator manager will trigger an on demands operator/s according to the desired command.
Once triggered the on demand operators will communicate with the OpenSearch clusters through the OpenSearch Gateway using OpenSearch REST API, and will communicate with kubernetes through k8s APIs, modifying resources files as needed.




