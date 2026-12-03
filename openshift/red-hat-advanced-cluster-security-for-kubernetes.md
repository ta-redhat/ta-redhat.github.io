# Red Hat Advanced Cluster Security for Kubernetes

## What is it?
**Red Hat Advanced Cluster Security for Kubernetes, powered by StackRox technology, is a Kubernetes-native security platform that protects applications across the build, deploy, and runtime stages of the software lifecycle.**

Rather than bolting generic security tools onto Kubernetes, it's built specifically to understand Kubernetes constructs — so policies and vulnerability detection apply natively to clusters, workloads, and namespaces.

## How does it work?
Advanced Cluster Security integrates with your CI/CD pipelines and image registries for continuous vulnerability scanning before deployment, then applies deploy-time and runtime policies to block risky workloads from running in the first place. It delivers Kubernetes security posture management (KSPM) to harden cluster infrastructure against targeted exploits, and provides hundreds of built-in compliance controls mapped to standards like CIS and NIST. It can be deployed self-managed inside your own Kubernetes infrastructure or consumed as a fully managed SaaS (Cloud Service), and a dedicated "for Virtualization" variant extends the same visibility and policy enforcement to VM workloads on OpenShift Virtualization Engine.

## Why do I need it?
Generic security tooling often misses Kubernetes-specific risk — a misconfigured pod policy or overly permissive service account can slip past traditional scanners entirely. Advanced Cluster Security gives DevOps and InfoSec teams one Kubernetes-native view of vulnerabilities and policy violations across the whole application lifecycle, from first commit through production.

## Can I try it?
Yes — ACS has two trial paths on the [product trials center](https://www.redhat.com/en/products/trials) (also listed on the [OpenShift developer download page](https://developers.redhat.com/products/openshift/download)):

- **60-day self-managed ACS trial**: install and evaluate Advanced Cluster Security for Kubernetes yourself.
- **60-day ACS Cloud Service trial**: managed cloud service; requires an existing Kubernetes-based cluster to connect (trial instances are deleted when the trial ends).

For a free OpenShift platform preview first, use the **[Developer Sandbox](https://developers.redhat.com/developer-sandbox)**.

## Where do I get it?
Included with Red Hat OpenShift Platform Plus; also available as a standalone subscription or managed cloud service (via AWS Marketplace). **Contact Red Hat sales**: [https://www.redhat.com/en/contact](https://www.redhat.com/en/contact).

**AWS Marketplace pricing** ([listing](https://aws.amazon.com/marketplace/pp/prodview-epwnwxab4jwdo)): the Advanced Cluster Security Cloud Service is billed on-demand at **$0.028 per vCPU per hour** across secured Kubernetes/OpenShift clusters, with no upfront commitment and the ability to cancel anytime. A 60-day free trial is available.

## Sources

- [https://www.redhat.com/en/technologies/cloud-computing/openshift/advanced-cluster-security-kubernetes](https://www.redhat.com/en/technologies/cloud-computing/openshift/advanced-cluster-security-kubernetes)
- [https://www.redhat.com/en/resources/advanced-cluster-security-for-kubernetes-datasheet](https://www.redhat.com/en/resources/advanced-cluster-security-for-kubernetes-datasheet)
