# Red Hat OpenShift Lightspeed

## What is it?
**Red Hat OpenShift Lightspeed is a generative AI virtual assistant built directly into the OpenShift web console, letting users ask natural-language questions about OpenShift and get step-by-step guidance in return.**

It's aimed at users of every skill level — helping new users learn OpenShift faster while also speeding up day-to-day troubleshooting for experienced administrators.

## How does it work?
OpenShift Lightspeed generates answers using the official OpenShift documentation (and, on ROSA clusters, ROSA-specific documentation automatically), with every knowledge answer linking back to the source documentation so you can verify where the information came from. Beyond answering questions, it helps troubleshoot directly: you can attach an alert message, a YAML file, or a pod's status information to the chat and ask what to do about it. It's installed via OperatorHub and requires OpenShift 4.15+ plus a supported LLM provider — IBM watsonx, OpenAI, Microsoft Azure OpenAI Service, or models served by Red Hat Enterprise Linux AI or Red Hat OpenShift AI. Red Hat doesn't provide or endorse a specific model; you bring your own connected provider.

## Why do I need it?
Learning OpenShift's full surface area, or diagnosing why a pod or alert is misbehaving, traditionally means digging through docs or escalating to someone more experienced. OpenShift Lightspeed shortens that loop: ask directly inside the console and get a documented, contextual answer immediately.

## Can I try it?
OpenShift Lightspeed is built into the OpenShift console, so the practical try-path is to run OpenShift first — via the **[Developer Sandbox](https://developers.redhat.com/developer-sandbox)**, **[OpenShift Local](https://developers.redhat.com/products/openshift-local)**, or a **[60-day OpenShift trial](https://www.redhat.com/en/products/trials)** — then enable Lightspeed where available for your edition. For enterprise enablement details, **[contact Red Hat sales](https://www.redhat.com/en/contact)**.

## Where do I get it?
Available through OpenShift OperatorHub; requires OpenShift 4.15+ and your own LLM provider subscription. If you don't yet have OpenShift, **contact Red Hat sales**: [https://www.redhat.com/en/contact](https://www.redhat.com/en/contact).

## Sources

- [https://www.redhat.com/en/technologies/cloud-computing/openshift/lightspeed](https://www.redhat.com/en/technologies/cloud-computing/openshift/lightspeed)
- [https://developers.redhat.com/products/openshift/lightspeed](https://developers.redhat.com/products/openshift/lightspeed)
