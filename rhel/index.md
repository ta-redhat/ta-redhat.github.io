# Red Hat Enterprise Linux (RHEL)

## What is it?
**Red Hat Enterprise Linux (RHEL) is a commercially supported, enterprise-grade Linux operating system that gives organizations a consistent, secure foundation for running applications across physical servers, virtual machines, private and public clouds, and edge devices.**

RHEL is Red Hat's flagship product and the OS layer underneath most of its other platforms (OpenShift, Ansible Automation Platform, and Red Hat AI all run on or alongside it). Instead of assembling and maintaining your own Linux distribution from open source components, you get a hardened, tested, and certified OS backed by a subscription that includes security patches, bug fixes, technical support, and a predictable multi-year lifecycle. It comes in two main editions — RHEL Server for general production workloads and RHEL for Workstations for high-performance graphics, animation, and scientific computing — and runs across x86, ARM, IBM Power, IBM Z, and IBM LinuxONE hardware.

The current major version, RHEL 10 (with updates such as 10.2 alongside RHEL 9.8), adds AI-readiness features, tools to reduce "drift" from container/image-mode use, confidential computing enhancements, and early post-quantum security support — continuing RHEL's pattern of evolving for cloud, containers, edge, and AI while keeping a stable, certified core.

## How does it work?
You install RHEL on a physical server, virtual machine, or cloud instance (RHEL images are available on AWS, Microsoft Azure, Google Cloud, and Oracle Cloud Infrastructure), or use a pre-built image from a cloud marketplace / cloud console. Once installed, the system is registered to a Red Hat subscription, which unlocks access to Red Hat's software repositories, security patches, and support. From there, Red Hat handles the ongoing work of testing and certifying updates, issuing security patches (including live kernel patching, so systems rarely need a reboot for critical fixes), and supporting the OS through a standardized lifecycle of full support, maintenance support, and an optional extended-life phase. Built-in tooling like Red Hat Lightspeed provides continuous vulnerability alerts and guidance, and features like image mode and edge-optimized images make it easier to manage consistent, automatically-updating fleets of systems at scale, including at the edge.

## Why do I need it?
Running production workloads on an unsupported or community Linux distribution leaves you without a vendor to fix problems, guarantee compatibility, or stand behind certifications. RHEL solves that with one consistent, certified OS that behaves the same everywhere — on-prem, VM, cloud, or edge.

It matters most if you're:

- Running mission-critical applications
- Pursuing compliance/security certifications
- Modernizing legacy infrastructure (e.g., migrating off CentOS Linux 7, which reached end of life)
- Standing up AI workloads that need a predictable foundation to scale on
- Managing infrastructure at scale (hundreds to hundreds of thousands of nodes)

## Can I try it?
Yes — RHEL has several no-cost paths depending on how hands-on you want to get (full list on the [RHEL developer download page](https://developers.redhat.com/products/rhel/download)):

- **[Developer Sandbox](https://developers.redhat.com/developer-sandbox)**: spin up a RHEL VM in your browser via OpenShift Virtualization — no download or install.
- **[RHEL open lab](https://www.redhat.com/en/interactive-labs/enterprise-linux)**: lightweight browser lab with no structured instruction — explore a live RHEL system immediately.
- **[ISO / WSL downloads](https://developers.redhat.com/products/rhel/download)**: boot and DVD ISOs plus Windows Subsystem for Linux (WSL2) images via **[Red Hat Developer membership](https://developers.redhat.com/products/rhel/overview)** — free personal (up to 16) or **RHEL for Business Developers** (up to 25 entitlements per registered user).
- **[Red Hat build of Podman Desktop](https://developers.redhat.com/products/podman-desktop/download)**: run RHEL as a VM (or image-mode container) on your laptop.
- **[60-day product trial](https://www.redhat.com/en/technologies/linux-platforms/enterprise-linux/server/trial)** ([all product trials](https://www.redhat.com/en/products/trials)): a self-supported evaluation subscription (includes access to Satellite and Lightspeed) for internal proof-of-concept use.

## Where do I get it?
RHEL is sold directly through the **Red Hat Store**: [https://www.redhat.com/en/store](https://www.redhat.com/en/store). Current list pricing (1-year term):

- **RHEL Server, Self-Support**: [US$383.90](https://www.redhat.com/en/store/red-hat-enterprise-linux-server)
- **RHEL Server, Standard**: US$878.90
- **RHEL Server, Premium**: US$1,428.90
- **RHEL Workstation, Self-Support**: [US$196.90](https://www.redhat.com/en/store/red-hat-enterprise-linux-workstation)
- **RHEL Workstation, Standard**: US$328.90

For larger deployments, custom agreements, or if you want guidance on which subscription fits your environment, you can **contact Red Hat sales**: [https://www.redhat.com/en/contact](https://www.redhat.com/en/contact).

RHEL is also available as a pay-as-you-go image directly from the major cloud marketplaces, which bills usage through your existing cloud account instead of a separate Red Hat purchase:

- **AWS**: [Red Hat Enterprise Linux (RHEL) for AWS on AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-aezl6to7jjkao) — pay-as-you-go software fee starting around **$0.03/hour** for smaller instance types (e.g., t2.micro, t3.micro, m5.large), scaling up with instance size (e.g., ~$0.362/hour for c3.8xlarge); AWS EC2 compute costs are billed separately.
- **Microsoft Azure**: [Red Hat Enterprise Linux (RHEL) for Microsoft Azure on Azure Marketplace](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/redhat.rh-rhel?tab=overview)
- **Google Cloud**: [Red Hat Enterprise Linux (RHEL 9) on Google Cloud Marketplace](https://console.cloud.google.com/marketplace/product/rhel-cloud/rhel-9)
- **Oracle Cloud Infrastructure (OCI)**: [RHEL for OCI](https://www.oracle.com/cloud/red-hat/) is available as a first-party pay-as-you-go offering in the OCI Console (Oracle Universal Credits can cover the RHEL software fee); RHEL subscriptions are also listed on Oracle Cloud Marketplace. See also [Red Hat's Oracle partner page](https://www.redhat.com/en/partners/oracle).

A free 60-day trial is available for evaluation before purchasing on many of these paths.

## Related Products

- [Red Hat Satellite](<red-hat-satellite.md>) — patch, provisioning, and configuration management add-on for managing a RHEL fleet at scale
- [Red Hat Lightspeed for Red Hat Enterprise Linux](<red-hat-lightspeed-for-red-hat-enterprise-linux.md>) — proactive, AI-powered monitoring included with every RHEL subscription (formerly Red Hat Insights)
- [Red Hat Enterprise Linux Long-Life Add-On](<red-hat-enterprise-linux-long-life-add-on.md>) — yearly add-on for indefinite, no-end-date support on a specific RHEL release
- [Red Hat Device Edge](<red-hat-device-edge.md>) — edge-optimized RHEL plus MicroShift (lightweight Kubernetes from OpenShift) and Edge Manager for resource-constrained devices

## Learn more
Red Hat's [Topics](https://www.redhat.com/en/topics) index groups its educational content by subject. Here are the topics that relate most directly to RHEL, and a selection of articles worth reading.

**Topics related to RHEL:**

- [Linux](https://www.redhat.com/en/topics/linux)
- [Edge computing](https://www.redhat.com/en/topics/edge-computing)
- [Internet of Things](https://www.redhat.com/en/topics/internet-of-things)
- [IT management](https://www.redhat.com/en/topics/management)
- [Security](https://www.redhat.com/en/topics/security)

**Top articles:**

- [What is Linux?](https://www.redhat.com/en/topics/linux/what-is-linux)
- [Understanding Linux](https://www.redhat.com/en/topics/linux)
- [What is SELinux?](https://www.redhat.com/en/topics/linux/what-is-selinux)
- [What's the difference between Fedora and Red Hat Enterprise Linux?](https://www.redhat.com/en/topics/linux/fedora-vs-red-hat-enterprise-linux)
- [Why choose Red Hat for Linux?](https://www.redhat.com/en/topics/linux/why-choose-red-hat-enterprise-linux)
- [What is high availability?](https://www.redhat.com/en/topics/linux/what-is-high-availability)
- [What is the Linux kernel?](https://www.redhat.com/en/topics/linux/what-is-the-linux-kernel)
- [Understanding IT security](https://www.redhat.com/en/topics/security)
- [What is patch management (and automation)?](https://www.redhat.com/en/topics/management/what-patch-management-and-automation)
- [What is a CVE?](https://www.redhat.com/en/topics/security/what-is-cve)

## Sources

- [https://www.redhat.com/en/technologies/linux-platforms/enterprise-linux](https://www.redhat.com/en/technologies/linux-platforms/enterprise-linux)
- [https://developers.redhat.com/products/rhel/download](https://developers.redhat.com/products/rhel/download)
- [https://developers.redhat.com/products/podman-desktop/download](https://developers.redhat.com/products/podman-desktop/download)
- [https://www.redhat.com/en/interactive-labs/enterprise-linux](https://www.redhat.com/en/interactive-labs/enterprise-linux)
- [https://www.redhat.com/en/store](https://www.redhat.com/en/store)
- [https://www.redhat.com/en/contact](https://www.redhat.com/en/contact)
- [https://aws.amazon.com/marketplace/pp/prodview-aezl6to7jjkao](https://aws.amazon.com/marketplace/pp/prodview-aezl6to7jjkao)
- [https://azuremarketplace.microsoft.com/en-us/marketplace/apps/redhat.rh-rhel?tab=overview](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/redhat.rh-rhel?tab=overview)
- [https://console.cloud.google.com/marketplace/product/rhel-cloud/rhel-9](https://console.cloud.google.com/marketplace/product/rhel-cloud/rhel-9)
- [https://www.oracle.com/cloud/red-hat/](https://www.oracle.com/cloud/red-hat/)
- [https://www.redhat.com/en/partners/oracle](https://www.redhat.com/en/partners/oracle)
- [https://www.redhat.com/en/topics](https://www.redhat.com/en/topics)
