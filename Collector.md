The collector is one of the Clouditor micro-service. It's task is to discover resource and collect evidences about the technical configuration of the resource. It conforms to the *evidence collector* service of the MEDINA framework.

Each collector should hold a *configuration* and needs the following information
* Which Cloud providers should be discovered
* The credentials to access the API of the cloud provider
* A possible filter, e.g. to only retrieve resources from certain resource groups
* A "link" to a target Cloud service, as defined in the Orchestrator
* The URL of the orchestrator and an evidence store

Open Questions:
* Can one collector discover more than one account of a particular cloud provider?

## Communication with Evidence Store

The collector will send its discovered evidence to the evidence store using the gRPC API.

## Communication with the Orchestrator

Should the collector somehow "register" itself at the orchestrator, so that he knows that its active?