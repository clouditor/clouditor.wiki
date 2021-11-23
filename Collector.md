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

--

## Discussion 

For simplicity reasons, we want to support collectors that are not directly reachable by the orchestrator. This means, that all communication is initiated by the collector and the orchestrator needs to wait for the collector to reach out again.

Collector ID. Needs to be generated on first launch and ideally stored somewhere, so that it is available on each consequent launch of the collector and it should be consistent across launches.

For now, all Cloud service specific configuration, e.g. credentials need to be configured (manually) on the collector. Currently, all service specific discoverers are tried. If they fail they are de-activated. In the future, we might want to make this more configurable.

### States

## UNINITIALIZED

This is the "start-up" state. The collector will try to connect to an orchestrator to "register" itself (using its collector ID) or to update its existing registration. If the communication to the orchestrator is not available, it will be retried (indefinitely?). 

Depending on the reply, the following state change occur:
* If the orchestrator has already assigned the collector (ID) to a target service (ID), we are changing to ASSIGNED
* If collector (ID) is not yet assigned, we are going to the state UNASSIGNED

## UNASSIGNED

This means, that we have once successfully established a connection to an orchestrator, but have not been assigned to a target cloud service, yet. We are waiting for the orchestrator (or a human operating the orchestrator) to do so. We will retry with an `AssignmentRequest` until we get one. If during this request, the connection to the orchestrator fails, e.g. because of a network error, we go back to the UNINITIALIZED state. The `AssignmentResponse` will contain additional configuration parameters, such as the target cloud service (ID) this collector should collect evidences for, as well as the URL for the next assessment tool and the evidence store.

Note: The UNINITIALIZED and UNASSIGNED states might be very similar (expect maybe the retry patterns) and could possible be merged.

## ASSIGNED

Yeah, all systems are Go. The collector can collect evidences, either continuously (e.g. Clouditor) or once (Codyze) and send its evidences to the assessment tool as well as to the evidence store.

## Optional. Trigger API in Collector

Optionally, the collector itself could offer a small API that the orchestrator could use to trigger the state changes instead of waiting. This requires bi-directional communication between orchestrator and collector.
