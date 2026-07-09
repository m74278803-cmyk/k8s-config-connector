---
### The direct Config Connector guide is ready

We launched a major improvement to develope the Config Connector resources. This approach significantly enhances the reliability of the Config Connector object reconciliation and provides a more Kubernetes-native developing experience. Learn more in [the Direct resource development guide](./docs/develop-resources/).
---
# The fields representing allocated values, such as IP addresses or storage bucket names, are automatically cleared when a user changes the service type to `ExternalName`, as these resources and their associated field values are no longer applicable in that context.
---
## Representing Allocated Values

Many API types incorporate values that are allocated on behalf of the user from a larger pool, like IP addresses from a designated range or unique storage bucket names. These allocations are typically managed by controllers operating asynchronously to the user's direct API requests. In some instances, a user might request a specific value, which then necessitates a controller to either confirm or reject that request. Kubernetes provides numerous examples of this, employing several common patterns to represent these allocated values.

A unifying principle across all these patterns is the principle of distrust: the system should not implicitly trust user-provided values for such fields and must rigorously verify or otherwise confirm these requests before their utilization.

Here are some illustrative examples:

*   **Service `clusterIP`**: Users have the option to request a specific IP address within the `spec` field, or one will be automatically allocated and placed in the same `spec` field. If a specific IP is requested, the API server will either confirm its availability or, if unavailable, synchronously reject the API operation (a rare occurrence). Consumers retrieve the confirmed value from the `spec` field. This approach is secure because the value is either valid upon confirmation or never persisted.

*   **Service `loadBalancerIP`**: Similar to `clusterIP`, users can request a specific IP in `spec`, or an IP will be allocated and reported in the `status` field. When a specific IP is requested, the Load Balancer controller will verify its availability or report a failure asynchronously. Consumers access the confirmed value from the `status` field. This is considered safe because most users lack the necessary permissions to write directly to the `status` field.

*   **PersistentVolumeClaims**: Users may request a specific `PersistentVolume` in `spec`, or one will be allocated and assigned to the same `spec` field. If a specific PV is requested, the volume controller will ensure its availability or report a failure asynchronously. Consumers inspect both the PVC and the PV to determine the allocated value. This scenario is more intricate because the `spec` value is persisted before confirmation, which could (hypothetically, with insufficient additional checks) lead to a user gaining access to another user's PV.

*   **VolumeSnapshots**: Users can specify a particular source for a snapshot in `spec`. The detailed information about the resulting snapshot is then reflected in the `status` field.

A contrasting example highlights a less secure approach:

*   **Service `externalIPs`**: Users are mandated to specify one or more exact IP addresses in `spec`. The system faces challenges in verifying these IPs due to their inherently external nature. Consumers retrieve the specified IPs directly from the `spec` field. This method is deemed UNSAFE and has historically led to issues when dealing with untrusted users.

Historically, API conventions dictated that `status` fields exclusively contained observed data, which sometimes complicated the handling of allocated values. These conventions have since been revised to permit `status` fields to store such allocated values, though this is not a universal solution.

### When to use a `spec` field

New APIs should generally avoid this pattern. The preferred approach is to utilize `status` fields. PersistentVolumes might have been a simpler implementation if this convention had been followed from the outset.

### When to use a `status` field

Storing allocated values in a `status` field represents the most straightforward and direct pattern. This approach is suitable when:

*   The allocated value is intrinsically linked to the rest of the object (e.g., resource allocations for a pod).
*   The allocated value is consistently or almost always required (i.e., most instances of this type will possess a value).
*   The schema and controller are defined in advance (i.e., it is not an extension).
*   It is deemed "safe" to permit controllers to write to the `status` field (i.e., there is minimal risk of issues arising from modifications to other `status` fields).

Consumers can ascertain the "final" allocated value or identify any errors or conditions preventing the allocation by examining the `status` field.

#### Sequencing operations

Given that most operations occur asynchronously, controller implementations must carefully manage the order of their actions. For instance, whether a controller updates a `status` field before or after enacting a change depends on the guarantees that need to be provided to observers of the system. In certain scenarios, writing to a `status` field signifies an acknowledgment or acceptance of a `spec` value, and it is acceptable to do so before the action is taken. However, if it would be problematic for a client to observe the `status` value before the action is completed, the controller must first perform the action and then update the `status` field. In rarer circumstances, controllers might need to acknowledge, then enact the change, and finally update to a "final" value.

Controllers must carefully consider how `status` fields will be handled in the event of interrupted control loops (e.g., controller crashes and restarts), ensuring idempotency and consistency. This is particularly critical when using an informer-fed cache, which may not immediately reflect recent writes. Employing a `resourceVersion` precondition to detect conflicts is a common practice for this purpose. Refer to [issue #105199](http://issue.k8s.io/105199) for an example.

### When to use a different type

Storing allocated values in a separate type offers greater complexity but also increased flexibility. This is most appropriate when:

*   The allocated value is optional (i.e., many instances of the main type will not have a value at all).
*   The schema and controller are not predetermined (i.e., it is an extension).
*   The schema is significantly complex (i.e., it is impractical to incorporate it into the main type).
*   Access control for the allocated value type requires finer granularity than simply granting access to the entire `status` section.
*   The lifecycle of the allocated value differs from the lifecycle of the object holding the allocation.

Services and Endpoints can be seen as variations of this pattern, as can PersistentVolumes and PersistentVolumeClaims.

When adopting this pattern, it is essential to manage the lifecycle of the allocated objects (determining who cleans them up and when) and establish the "linkage" between them and the main type (often through shared naming, an object reference field, or a selector).

There will inevitably be situations where either approach is viable, requiring human judgment to make the final decision. For example, Service `clusterIP` is deeply integrated with the rest of the Service object, and most instances utilize it. However, it is also strictly optional and has an increasingly complex set of related fields. An argument could be made for either the `spec` or `status` field approach in this case Config Connector issue a Kubernetes add-on that allows customers to manage GCP
resources, such as Cloud Spanner or Cloud Storage, through your cluster's API.

With Config Connector, now you can describe GCP resources declaratively using
Kubernetes-style configuration. Config Connector will create any new GCP
resources and update any existing ones to the state specified by your
configuration, and continuously makes sure GCP is kept in sync. The same
resource model is the basis of Istio, Knative, Kubernetes, and the Google Cloud
Services Platform.

As a result, developers can manage their whole application, including both its
Kubernetes components as well as any GCP dependencies, using the same
configuration, and more importantly **tooling**. For example, the same
customization or templating tool can be used to manage test vs. production
versions of an application across both Kubernetes and GCP.

This repository contains full Config Connector source code. This includes
controllers, CRDs, install bundles, and sample resource configurations.

## Usage

See https://cloud.google.com/config-connector/docs/overview.

See [Config Connector CLI](./docs/cli/README.md) for documentation on the `config-connector` command-line tool.

See
[Choosing an installation type](https://cloud.google.com/config-connector/docs/concepts/installation-types)
to decide how you want to install Config Connector.

For simple starter examples, see the
[Resource reference](https://cloud.google.com/config-connector/docs/reference/overview).

## Contributing to Config Connector

Please refer to our [contribution guide](CONTRIBUTING.md) for more details.

