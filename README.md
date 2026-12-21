# Mohamed Ali Ghouma

**DevOps Engineer · Kubernetes, GitOps & AWS**

[Portfolio](https://mohamedalighouma.github.io/) · [LinkedIn](https://www.linkedin.com/in/mohamed-ali-g/)

I help application teams deploy and troubleshoot services across Kubernetes clusters. On a multi-cluster RKE2 platform running **150+ services**, I work on everything from Helm chart conventions to tracing why a request fails between two services.

## Selected projects

| Project | Where to start |
| --- | --- |
| [CareerOps AI](https://github.com/mohamedalighouma/careerops-ai) | Follow the [GitHub Actions workflow](https://github.com/mohamedalighouma/careerops-ai/blob/main/.github/workflows/ci.yml) from linting to PostgreSQL migration checks and worker crash recovery. |
| [Kubernetes networking](https://github.com/mohamedalighouma/zlb) | Trace a request from [NGINX Ingress](https://github.com/mohamedalighouma/zlb/blob/main/zlb-ingress.yaml) through [Service port 8081](https://github.com/mohamedalighouma/zlb/blob/main/svc-zlb.yml) to [container port 444](https://github.com/mohamedalighouma/zlb/blob/main/zlb-deployment.yaml). |
| [Kubernetes resource management](https://github.com/mohamedalighouma/Kubernetes) | Explore how resource requests affect scheduling and how a namespace quota constrains workloads in this [CKAD guide](https://github.com/mohamedalighouma/Kubernetes/blob/main/ckad_resources_quota_adhd_readme.md). |
| [Performance testing](https://github.com/mohamedalighouma/Taurus) | Compare the [Taurus configuration](https://github.com/mohamedalighouma/Taurus/blob/master/blazedemo_config.yml) with the [JMeter test plan](https://github.com/mohamedalighouma/Taurus/blob/master/demo.jmx) it runs. |

## Platform experience

| Area | Engineering work |
| --- | --- |
| GitOps | Standardize Helm charts and use Argo CD to keep deployments consistent across clusters. |
| Networking & security | Trace traffic through ingress and Istio, diagnose mTLS failures and troubleshoot Kubernetes RBAC. |
| Cloud infrastructure | Provision Amazon EKS clusters with Terraform and automate application delivery with Jenkins. |
| Observability | Use Prometheus metrics, Grafana dashboards and application logs to investigate incidents. |

## A problem I like solving

**A deployment is healthy in Argo CD, but clients still get timeouts.** I follow the request from the ingress to the service endpoints, check how the mesh handles TLS and authorization, then compare proxy logs with application metrics. For long-lived WebSocket connections, I also check upgrade headers and idle timeouts.

I work in French and English and speak Arabic. [Connect with me on LinkedIn](https://www.linkedin.com/in/mohamed-ali-g/).
