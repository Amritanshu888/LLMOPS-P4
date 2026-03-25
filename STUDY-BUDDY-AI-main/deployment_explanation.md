# Deployment.yaml File Explanation

## API Version and Kind
- **`apiVersion: apps/v1`** - Specifies the Kubernetes API version to use. `apps/v1` is the stable API version for Deployments, ReplicaSets, and other workload resources.
- **`kind: Deployment`** - Declares that this Kubernetes resource is a Deployment, which manages a set of identical pods and provides declarative updates.

## Metadata
- **`metadata:`** - Section containing data that uniquely identifies the Deployment.
  - **`name: llmops-app`** - The unique name of this Deployment resource within the namespace.

## Spec (Specification)
- **`spec:`** - The desired state specification for the Deployment.

### Replicas
- **`replicas: 2`** - Specifies that 2 identical pods should be running at all times.

### Selector
- **`selector:`** - Defines how the Deployment identifies which pods it manages.
  - **`matchLabels:`** - The Deployment will manage pods with specific labels.
    - **`app: llmops-app`** - Only pods with this label will be managed by this Deployment.

### Pod Template
- **`template:`** - Describes the pods that will be created.
  - **`metadata:`** - Metadata for the pods.
    - **`labels:`** - Labels assigned to the pods.
      - **`app: llmops-app`** - A key-value label identifying these pods as part of the llmops-app application.

### Pod Spec
- **`spec:`** - Specification for the pod's contents.
  - **`containers:`** - List of containers to run in the pod.
    - **`- name: llmops-app`** - The name of the container (starts with a dash indicating it's the first item in a list).
    - **`image: dataguru97/studybuddy:v17`** - The container image to use, hosted on Docker Hub under user `dataguru97`, repository `studybuddy`, with tag `v17`.
    - **`ports:`** - List of ports to expose from the container.
      - **`- containerPort: 8501`** - Exposes port 8501 from the container (commonly used by Streamlit applications).
    
### Environment Variables
- **`env:`** - Environment variables to set in the container.
  - **`- name: GROQ_API_KEY`** - Defines an environment variable named `GROQ_API_KEY`.
    - **`valueFrom:`** - Indicates the value should come from an external source rather than being hardcoded.
      - **`secretKeyRef:`** - References a Kubernetes Secret resource.
        - **`name: groq-api-secret`** - The name of the Secret resource containing the value.
        - **`key: GROQ_API_KEY`** - The specific key within the Secret to use as the value.

## Summary
This Deployment creates and manages 2 replicas of a containerized Streamlit application (on port 8501) that requires a GROQ API key, which is securely stored in a Kubernetes Secret rather than being hardcoded in the YAML file.