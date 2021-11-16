The collector is one of the Clouditor micro-service. It's task is to discover resource and collect evidences about the technical configuration of the resource. It conforms to the *evidence collector* service of the MEDINA framework.

Each collector hold a global *configuration* which comprises the following information:
* The URL of the orchestrator and an evidence store
* A list of *discoverers* (see below).

A *discoverer* is a sub-module of the collector that is in charge of the actual discovery process and talks to the Cloud provider API. The discover logic is specific to the Cloud provider but the following configuration is common to each discoverer:
* Which Cloud providers should be discovered, determined by the type of the discoverer
* The credentials to access the API of the cloud provider
* An interval at which the discoverer runs
* A possible filter, e.g. to only retrieve resources from certain resource groups
* A "link" to a target Cloud service, as defined in the Orchestrator

Open Questions:
* Can one collector discover more than one account of a particular cloud provider? If yes, how can we provide the credentials? It would make it easier, if we do not allow this and instead specify that an additional collector is needed.

## Communication with Evidence Store

The collector will send its discovered evidence to the evidence store using the gRPC API.

## Communication with the Orchestrator

Should the collector somehow "register" itself at the orchestrator, so that he knows that its active?