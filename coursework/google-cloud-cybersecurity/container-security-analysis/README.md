# Container security analysis

The activity asked for a review of one container configuration and a short checklist a development team could reuse in a container-build lifecycle. Each item needed a brief statement of a security practice, a short explanation tied to that configuration, and a mark when the configuration already met the practice.

The course scenario is Cymbal Bank, which wants containers for its web and mobile banking apps. The image in the activity is still in staging. Notes in the activity say the image is pulled from a trusted registry, a vulnerability scan reported a kernel-level issue in the image, and one Kubernetes service account has unrestricted access. The bank does not yet have a container-build lifecycle.

The activity uses container images and registries, image vulnerability scanning, Kubernetes service accounts, and role-based access control. Practices it tells the analyst to consider are trusted images, scanning, and limiting account privileges.

Skills demonstrated: reading a container configuration, relating a finding to a security practice, and writing checklist items another team can apply.

Completed as part of the Google Cloud Cybersecurity Certificate (Coursera).

Completed work: The checklist marks two practices as already in place: the image comes from a trusted source, and the image was scanned for vulnerabilities. Two practices are still open: patch the kernel-level vulnerability, and apply role-based access control together with least privilege. Each item includes a sentence or two on the configuration and how the practice addresses it.
