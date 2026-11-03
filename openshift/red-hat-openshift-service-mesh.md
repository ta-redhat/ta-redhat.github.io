# Red Hat OpenShift Service Mesh

## What is it?
**Red Hat OpenShift Service Mesh gives you a uniform way to connect, secure, monitor, and control communication between microservices — without changing a single line of application code.**

As applications break apart into many small, independently deployed microservices, keeping track of how they talk to each other, securing those connections, and diagnosing failures gets hard fast. Service Mesh exists to manage exactly that layer of communication.

## How does it work?
Built on the open source **Istio**, **Envoy**, and **Kiali** projects, OpenShift Service Mesh inserts itself into service-to-service traffic to provide discovery, load balancing, service-to-service authentication, failure recovery, metrics, and more advanced capabilities like A/B testing, canary rollouts, and end-to-end tracing — all configured centrally rather than coded into each service. The Istioctl CLI and Kiali/OpenShift Service Mesh Console dashboards give visibility into and control over the mesh. It's production-ready, pre-validated, and fully supported on OpenShift, and integrates with other OpenShift capabilities like GitOps, Observability, and OpenShift Virtualization — the latest release (3.4) even brings AI-powered diagnostics via Red Hat OpenShift Lightspeed into Kiali as a technology preview.

## Why do I need it?
Once an app has more than a few microservices, implementing consistent security, retries, and observability in every service's code becomes impractical — and inconsistent implementations become a real risk. Service Mesh applies those policies uniformly at the infrastructure layer instead, supporting zero-trust networking at scale regardless of language.

## Can I try it?
Yes — try Service Mesh as part of OpenShift:

- **[Developer Sandbox](https://developers.redhat.com/developer-sandbox)**: 30-day hosted OpenShift cluster.
- **[OpenShift Local](https://developers.redhat.com/products/openshift-local)** or a **[60-day OpenShift trial](https://www.redhat.com/en/products/trials)** where you can install the Service Mesh operators.

## Where do I get it?
Included with Red Hat OpenShift — install the operator from OperatorHub. If you don't yet have OpenShift, **contact Red Hat sales**: [https://www.redhat.com/en/contact](https://www.redhat.com/en/contact).

## Sources

- [https://www.redhat.com/en/technologies/cloud-computing/openshift/what-is-openshift-service-mesh](https://www.redhat.com/en/technologies/cloud-computing/openshift/what-is-openshift-service-mesh)
- [https://www.redhat.com/en/blog/introducing-red-hat-openshift-service-mesh-34](https://www.redhat.com/en/blog/introducing-red-hat-openshift-service-mesh-34)
