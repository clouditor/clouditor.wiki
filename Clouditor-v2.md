# Approach

* Requirements Analysis
* API definition, i.e. Protobuf/gRPC
* Components definition
* ...

# Requirements
* Multi-Cloud
* Policies
* Trustworthy Evidence Storage
* Discovery of cloud resources (as in v1)
* Evaluation: 
  * Calculate metrics, e.g. regarding RBAC role assignments, blob containers, ...
    * OR take metrics/measurements from external tools
  * Evaluate detection rules (i.e. evaluate if a measurement is good/bad)


* Metrics API operations
  * get metric
  * list metrics
  * add new metric
  * delete metric
  * add metric measurement value

* Object types
  * metric object
    * ID
    * name
    * description
    * input type
    * scale
  * measurement value object
    * metric id
    * asset id
    * value

