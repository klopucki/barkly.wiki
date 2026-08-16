# Barkly Infrastructure

Barkly uses Docker, Kubernetes and Helm as separate infrastructure
layers. This page is a high-level architectural overview; implementation
details and commands remain close to the code in the repository.

## Layers

``` text
Source code
    |
    v
Docker
    |
    | packages applications as images
    v
Kubernetes
    |
    | runs and manages workloads
    v
Helm
    |
    | packages Kubernetes resources as a release
    v
Barkly deployment
```

## Docker

Docker packages the API and web application into reproducible container
images. CI already builds and publishes Barkly images.

Image versioning and release automation are separate topics and will be
introduced later.

## Kubernetes

Kubernetes manages the running application:

-   Angular/Nginx web application
-   Spring Boot API
-   PostgreSQL
-   internal Services
-   Traefik Ingress
-   persistent PostgreSQL storage
-   API health probes
-   resource requests and limits
-   Horizontal Pod Autoscaler
-   Pod Disruption Budget

``` text
                       Client
                         |
                         v
                  Traefik / Ingress
                         |
                +--------+--------+
                |                 |
                v                 v
              Web                 API
            Service             Service
                |                 |
                v                 v
            Web Pod          API Pods 2-5
                                  |
                                  v
                          PostgreSQL Service
                                  |
                                  v
                         PostgreSQL StatefulSet
                                  |
                                  v
                           Persistent storage
```

## Helm

Helm is a management layer on top of Kubernetes.

It renders Kubernetes manifests from templates and `values.yaml`, sends
them to Kubernetes and manages the resulting resources as a single
release.

``` text
values.yaml + templates
          |
          v
         Helm
          |
          v
Kubernetes manifests
          |
          v
      Kubernetes
```

This provides centralized configuration, conditional resources,
upgrades, release history and rollback.

## Networking

Application Services use `ClusterIP` and remain internal to Kubernetes.

External HTTP traffic enters through Traefik:

``` text
/       -> barkly-web
/api    -> barkly-api
```

PostgreSQL is not exposed externally. The API reaches it using
`barkly-postgres:5432`.

For the local Rancher Desktop cluster, Traefik may require a
port-forward when its LoadBalancer address is not directly reachable
from Windows.

## Availability

The API normally runs with at least two replicas.

Readiness probes keep unavailable Pods out of Service traffic. Liveness
probes allow unhealthy containers to be restarted. Startup probes give
Spring Boot time to initialize.

HPA can increase the API replica count under CPU load. The
PodDisruptionBudget preserves at least one API Pod during voluntary
disruptions.

## Persistent Data

PostgreSQL runs as a StatefulSet and stores data through a
PersistentVolumeClaim. Recreating the PostgreSQL Pod does not remove
data while persistent storage remains available.

The current database setup is intended for local development and does
not provide replication or high availability.

## Development Workflow

For ordinary feature development, applications can still run directly
from the IDE or existing local tooling.

Kubernetes and Helm provide a complete integration environment when the
whole stack needs to run together.

As Barkly grows into more services, unchanged services and
infrastructure dependencies can run in containers while the service
currently being developed can remain local.

## Current Scope

Implemented:

-   Docker images
-   Kubernetes workloads
-   persistent PostgreSQL storage
-   Ingress routing
-   health probes
-   resource management
-   HPA
-   PodDisruptionBudget
-   Helm chart and release management

Deferred:

-   production environments
-   environment-specific Helm values
-   automatic Helm deployment from CI
-   immutable image versioning
-   application release/version strategy
-   production secret management
-   database high availability

## Detailed Documentation

Implementation-level documentation is kept in:

``` text
infra/README.md
infra/k8s/README.md
infra/helm/barkly/README.md
```
