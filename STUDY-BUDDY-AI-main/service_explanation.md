# Service.yaml File Explanation

## API Version and Kind
- **`apiVersion: v1`** - Specifies the Kubernetes API version to use. `v1` is the core API group containing fundamental resources like Services, Pods, and ConfigMaps.
- **`kind: Service`** - Declares that this Kubernetes resource is a Service, which provides a stable endpoint for accessing a set of pods.

## Metadata
- **`metadata:`** - Section containing data that uniquely identifies the Service.
  - **`name: llmops-service`** - The unique name of this Service resource within the namespace.

## Spec (Specification)
- **`spec:`** - The desired state specification for the Service.

### Selector
- **`selector:`** - Defines which pods the Service will route traffic to.
  - **`app: llmops-app`** - The Service will forward traffic to any pod with the label `app: llmops-app`. This matches the label defined in the Deployment's pod template.

### Ports
- **`ports:`** - List of ports that the Service will expose.
  - **`- port: 80`** - The port number that the Service listens on. External clients (or other services within the cluster) will connect to this port.
  - **`targetPort: 8501`** - The port number on the target pods where the application is actually listening. In this case, port 8501 (Streamlit's default port) on the pods. The Service forwards traffic from its `port` (80) to the pods' `targetPort` (8501).

### Service Type
- **`type: NodePort`** - Specifies the Service type, which determines how the Service is exposed:
  - **NodePort** exposes the Service on a static port (typically in the range 30000-32767) on each node's IP address.
  - This allows external traffic to access the Service using `http://<node-ip>:<node-port>`.
  - Other service types include:
    - `ClusterIP` (default) - Only accessible within the cluster
    - `LoadBalancer` - Exposes the Service externally using a cloud provider's load balancer
    - `ExternalName` - Maps the Service to an external DNS name

## Summary
This Service creates a stable networking endpoint for accessing the `llmops-app` pods. It maps:
- **External/Internal access:** Port 80 → Pod port 8501
- **Access methods:**
  - **Within the cluster:** `http://llmops-service:80` (using Service DNS name)
  - **From outside the cluster:** `http://<any-node-ip>:<node-port>` (when using NodePort type)

## Relationship with Deployment
This Service works in conjunction with the Deployment by:
1. Using the same label selector (`app: llmops-app`) to find pods created by the Deployment
2. Providing a consistent endpoint even as pods are created, destroyed, or scaled
3. Automatically load-balancing traffic across all healthy pods matching the selector
4. Enabling external access to the Streamlit application running inside the cluster

## Port Configuration Notes
- **Port 80 (standard HTTP port):** Makes the application accessible without specifying a port number in the URL (if using HTTP)
- **TargetPort 8501:** Matches the `containerPort: 8501` defined in the Deployment's pod spec, ensuring traffic reaches the Streamlit application