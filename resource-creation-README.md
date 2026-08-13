# Deploying the Application to Kubernetes

This guide explains how to deploy the intent classifier application to a Kubernetes cluster using the provided manifest files, and how to expose it externally through a Traefik Ingress controller.

## Prerequisites

- A running Kubernetes cluster. (See [./03-create-k8s-cluster.md](../03-create-k8s-cluster.md) for instructions on creating an EKS cluster).
- `kubectl` configured to communicate with your cluster. You can verify this with `kubectl config current-context`.
- `helm` installed locally (see [Install Helm](#install-helm) below).

## Deployment Steps

Navigate to this directory (`04-k8s-manifests`) before running the commands.

### 1. Create the Namespace

First, create a dedicated namespace for the application. This provides a scope for names and acts as a way to divide cluster resources.

```bash
kubectl apply -f namespace.yaml
```

This command uses `namespace.yaml` to create the `intent-namespace`.

### 2. Deploy the Application

Next, deploy the application using the `deployment.yaml` manifest. This will create a Deployment object, which manages the state of your application's Pods, handling scaling and rollouts.

```bash
kubectl apply -f deployment.yaml -n intent-namespace
```

### 3. Expose the Application with a Service

Finally, create a Service to expose the application pods. The `service.yaml` manifest defines a `NodePort` service. This makes the application accessible on a static port on each of the cluster's nodes, which is useful for testing.

```bash
kubectl apply -f service.yaml -n intent-namespace
```

## Verify the Deployment

After applying the manifests, you can check the status of your resources:

```bash
# Check if the pods are running (they should be in a 'Running' state)
kubectl get pods -n intent-namespace

# Check if the service has been created
kubectl get service -n intent-namespace
```

### Quick smoke test via NodePort

Before setting up an Ingress, you can confirm the app responds by hitting it directly on a node's external IP and the service's NodePort.

```bash
# List nodes and their external IPs
kubectl get nodes -o wide

# Send a test request (replace with your actual node IP and NodePort)
curl -X POST http://<NODE_EXTERNAL_IP>:<NODE_PORT>/predict \
  -H "Content-Type: application/json" \
  -d '{"text":"Hallo"}'
```

> Note: for this to work, the node's security group / firewall must allow inbound traffic on the NodePort (typically in the `30000-32767` range).

At this point, the application is running inside the cluster and reachable via NodePort, but it isn't yet exposed behind a proper hostname. The next step is to set up an Ingress resource fronted by Traefik.

## Install Helm

@TODO link to helm installation guide: [./Installation-docs/helm-installation.md](./Installation-docs/helm-installation.md)

## Set Up the Traefik Ingress Controller Using Helm

@TODO link to traefik installation guide: [./05-traefik-installation.md](./05-traefik-installation.md)

## Configure the Ingress Resource

Edit `06-ingress.yaml` to include your domain or ELB DNS name: [./06-ingress.yaml](./06-ingress.yaml)

Apply the manifest:

```bash
kubectl apply -f 06-ingress.yaml -n intent-namespace
```

Confirm the Ingress was created and has an address assigned:

```bash
kubectl get ingress -n intent-namespace
```

## Test External Access

If you're using a real domain, point its DNS `A`/`CNAME` record at the Traefik LoadBalancer's address and skip the `--resolve` step below.

For quick testing without changing DNS, resolve the hostname to the load balancer's IP manually:

```bash
# Look up the IP address behind the ELB/LoadBalancer DNS name
getent ahosts <ELB_DNS_NAME_OR_ADDRESS>
```

Then send a request, forcing `curl` to resolve your test hostname to that IP:

```bash
curl --resolve example.com:80:18.157.243.218 \
  -X POST http://example.com/predict \
  -H "Content-Type: application/json" \
  -d '{"text":"cancel subscription"}'
```

A successful response confirms traffic is flowing: client → Traefik LoadBalancer → Ingress → Service → Pod.

## Cleanup

To remove everything created in this guide:

```bash
kubectl delete -f 06-ingress.yaml -n intent-namespace
kubectl delete -f service.yaml -n intent-namespace
kubectl delete -f deployment.yaml -n intent-namespace
kubectl delete -f namespace.yaml
helm uninstall traefik -n traefik
kubectl delete namespace traefik
```