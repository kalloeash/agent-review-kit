# Pass 5: infrastructure, delivery and supply chain

Prefix: IN. Goal: is what runs the same as what the code says, and can it be trusted from commit to production.

Questions
- Infrastructure code: does it compile, does it describe every environment, is production deployed from it?
- Network exposure: public endpoints, open ports, firewall rules, public storage, private links.
- Identities of pipelines and workloads: rights, scope per environment, secrets with their end dates, federation.
- Secrets: where do they live, how do they reach the workload, when were they last rotated?
- Pipelines: do the gates run and can they fail the build? What runs with which rights? Who can change them?
- Images and dependencies: base image age, known vulnerabilities, pinning, update process, bill of materials.
- Releases: how is a version made, promoted and rolled back? Does every environment get the same artefact?
- Logging, monitoring and alerts: what exists, who gets the alert?
- Drift: what was changed by hand and not written back?

Where to look: infrastructure code and parameter files, pipeline definitions and templates, Dockerfiles, lock files,
deployment scripts; the platform exports when given.

Use: all dependency, image, secret and infrastructure-code scan results; the inventory, role assignments and change
log of the platform when given.
