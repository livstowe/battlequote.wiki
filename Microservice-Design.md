# Service Proxy
// TODO: Fill this in.
# Service Agent
// TODO: Fill this in.

# Alternative Service Tools

## Kubernetes
[Repository](https://github.com/kubernetes/kubernetes)

### Description
Kubernetes is an open source system for managing containerized applications across multiple hosts, providing basic mechanisms for deployment, maintenance, and scaling of applications.

### Decision
This was initially used with the Google Container Engine, but was more configuration than was necessary.

## Docker Swarm
[Repository](https://github.com/docker/swarm)

### Description
Docker Swarm is native clustering for Docker. It turns a pool of Docker hosts into a single, virtual host.

### Decision
There was no default support for this in the Google Cloud Platform.
A dedicated VM would have needed to be created and managed.