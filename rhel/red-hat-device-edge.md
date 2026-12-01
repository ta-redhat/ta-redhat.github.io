# Red Hat Device Edge

## What is it?
**Red Hat Device Edge is a platform for running diverse workloads on resource-constrained edge devices (IoT gateways, industrial controllers, and similar) with operational consistency from core to cloud to edge.**

It combines an **edge-optimized Red Hat Enterprise Linux** image, the **Red Hat build of MicroShift** (lightweight Kubernetes derived from OpenShift’s edge capabilities), and — in the standard tier — **Red Hat Edge Manager** for fleet image building, over-the-air updates, and device lifecycle management. Ansible Automation Platform is commonly used alongside it for automation at the edge.

## How does it work?
You generate edge-optimized OS images from RHEL, deploy virtual or containerized workloads on small-form-factor hardware, and optionally orchestrate those containers with MicroShift so teams keep a consistent Kubernetes API from the datacenter out to disconnected or low-power sites. Edge Manager (standard tier) handles onboarding, GitOps-style consistent platform images across large fleets, OTA updates, and intelligent rollbacks when connectivity or on-site expertise is limited. Two subscription levels are published:

- **Red Hat Device Edge** (recommended) — RHEL + MicroShift + Edge Manager
- **Red Hat Device Edge Essentials** — RHEL + MicroShift (for teams that already have Ansible Automation Platform or another management approach)

## Why do I need it?
Full OpenShift is often too heavy for the smallest edge devices, and a one-off Linux image per site doesn’t scale to thousands of locations. Device Edge is the supported middle path: small enough for constrained hardware, consistent enough that app and ops teams reuse Kubernetes/RHEL skills.

It matters most if you're:

- Running containers or VMs on IoT/industrial edge hardware with limited CPU, memory, or connectivity
- Managing large fleets that need zero-touch provisioning and OTA updates
- Extending an OpenShift/RHEL estate to the far edge without inventing a separate stack

## Can I try it?
Yes — a **[60-day Red Hat Device Edge trial](https://www.redhat.com/en/products/trials)** is listed on the product trials center (self-supported; includes RHEL, MicroShift, and Edge Manager). Requires a Red Hat account; wait 90 days after a prior Device Edge trial expires before starting another.

## Where do I get it?
Device Edge is an enterprise subscription (not sold through the self-serve Red Hat Store as a simple SKU on the public storefront). **Contact Red Hat sales**: [https://www.redhat.com/en/contact](https://www.redhat.com/en/contact). Product overview: [https://www.redhat.com/en/technologies/device-edge](https://www.redhat.com/en/technologies/device-edge).

## Sources

- [https://www.redhat.com/en/technologies/device-edge](https://www.redhat.com/en/technologies/device-edge)
- [https://www.redhat.com/en/topics/edge-computing/microshift](https://www.redhat.com/en/topics/edge-computing/microshift)
- [https://www.redhat.com/en/products/trials](https://www.redhat.com/en/products/trials)
