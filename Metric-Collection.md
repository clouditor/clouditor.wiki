| Metric Name                   | Req's     | Rego Ref                                                                           | Comments |
|-------------------------------|-----------|------------------------------------------------------------------------------------|----------|
| TransportEncryptionEnabled    | OPS-21.3  | [Metric 1](https://github.com/clouditor/clouditor/blob/main/policies/metric1.rego) |          |
| TransportEncryptionEnforced   | OPS-21.3  |                                                                                    |          |
| TLSVersion                    | OPS-21.3  | [Metric 2](https://github.com/clouditor/clouditor/blob/main/policies/metric2.rego) |          |
| EncryptionAtRestEnabled       | OPS-21.3  | [Metric 3](https://github.com/clouditor/clouditor/blob/main/policies/metric3.rego) |          |
| EncryptionAtRestAlgorithm     | OPS-21.3  | [Metric 4](https://github.com/clouditor/clouditor/blob/main/policies/metric4.rego) |          |
| AnomalyDetectionEnabled       | OPS-12.4  |                                                                                    |          |
| LoggingEnabled                | "OPS-12.4 |
| OPS-13.7"                     |           | Depending on the resource or create separate metrics for each resource             |
| LogRetention                  | "OPS-12.4 |
| OPS-13.7"                     |           | Depending on the resource or create separate metrics for each resource             |
| AutomaticUpdatesEnabled       | OPS-18.6  |                                                                                    |          |
| AutomaticUpdatesInterval      | OPS-18.6  |                                                                                    |          |
| WebApplicationFirewallEnabled | OPS-21.3  |                                                                                    |          |
| NoObsoleteRuntimeVersion      | OPS-21.3  |                                                                                    |          |
| NoBroadAssignments            | OPS-21.3  |                                                                                    |          |
| NoMixedDuties                 | OPS-21.3  |                                                                                    |          |
