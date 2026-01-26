# Argo CD

## What is Argo CD?
- Argo CD is a declarative, GitOps continuous delivery tool for kubernetes.
- It enabled automated application deployment by syncing the desired state from a Git repository to a kubernetes cluster.
- Argo CD continuously monitors Git repositories and compares the actual cluster to the declared configuration. When differences are detected, it can alert users or automatically apply changes to bring the system into desires state.

## Why Argo CD?
- Application definitions, configurations, and environments should be declared and version controlled.
- Application deployment and lifecycle management should automated, auditable, and easy to understand.

---

## How it Works
- Argo CD follows the **GitOps** pattern of using Git repositories as the source of truth for defining the desired application state. Kubernetes manifests can be specified in several ways:
  - kustomize applications
  - helm charts
  - jsonnet files
  - plain directory of YAML/JSON files
  - Any custom config management tool configured as a config management plugin
- Argo CD automates the deployment of the desired application states in the specified target environments.
- Application deployments can track updates to branches, tags, or be pinned to a specific version of manifests at a Git commit.

---

## Architecture

- Argo CD is implemented as a kubernetes controller which continuously monitors running applications and compares the current, live state against the desired target state (as specified in the Git repo).
- A deployed application whose live state deviates from the target state is considered `OutOfSync`. Argo CD reports & visualizes the differences, while providing facilities to automatically or manually sync the live state back to the desired target state.
- Any modification made to the desired target state in the Git repo can be automatically applied and reflected in the specific target environments.

    ![Argo CD Architecture](images/architecture.png)

### Components
#### API Server
- The API server is a gRPC/REST server which exposes the API consumed by the Web UI, CLI, and CI/CD systems. It has the following responsibilities
  - application management and status reporting
  - invoking of application operations (eg: sync, rollback, user-defined actions)
  - repository and cluster credential management (stored as k8s secrets)
  - authentication and auth delegation to external identity providers
  - RBAC enforcement
  - listener/forwarder for Gut webhook events

#### Repository Server
- The repository server is an internal service which maintains a local cache of the Git repository holding the application manifests. 
- It is responsible for generating and returned the kubernetes manifests when provided the following inputs:
  - repository URL
  - revision (commit, tag, branch)
  - application path
  - template specific settings: parameters, helm values.yaml

#### Application Controller
- The application controller is a Kubernetes controller which continuously monitors running applications and compares the current, live state against the desired target state (as specified in the repo).
- It detects `OutOfSync` application state and optionally takes corrective action. It is responsible for invoking any iser defines hooks for lifecycle events (PreSync, Sync, PostSync).

---

## Core Concepts
- `Application`: A group of kubernetes resources as defines by a manifest. This is a Custom Resource Definition (CRD)
- `Application source type` which tool is used to build the application
- `Target State`: the desired state of an application, as represented by files in a Git repository
- `Live State`: The live state of that application. What pods etc.,  are deployed. 
- `Sync Status`: The process of making an application move to its target state. e.g. by applying changes to a kubernetes cluster.
- `Sync`: The process of making an application move to its target state. E.g. by applying changes to a Kubernetes cluster.
- `Sync operation status`: Whether a sync succeeded.
- `Refresh`: Compare the latest code in Git with the live satus. Figure out what is different.
- `Health`: The health of application, is it running correctly? Can it server requests?
- `Tool`: A tool to create manifests from a directory of files. 

---

## Installation
- ArgoCD has two types of installations: multi-tenant and core
### Multi-Tenant
- The multi-tenant installation is the most common way to install Argo CD. This type of installation is typically used to service multiple application developer teams in the organization and maintained by a platform team.
- The end-users can access Argo CD via the API server using the Web UI or `argocd` CLI. The `argocd` has to be configured using `argocd login <server-host>` command.

#### Non HA
- Not recommended for production use. This type of installation is typically used during evaluation period for demonstrations and testing.
- [`install.yaml`]() - Standard Argo CD installation with cluster-admin access. Use this manifest if you plan to use Argo CD to deploy application in the same cluster that Argo CD runs in. It will still be able to deploy to external clusters with inputted credentials.
- [`namespace-install.yaml`](): Installation of Argo CD which required only namespace level privileges (does not need cluster roles). Use this manifest set if you do not need Argo CD to deploy applications in the same cluster that Argo CD runs in, and will rely solely on inputted cluster credentials.

#### HA
- High Availability installation is recommended for production use. This bundle includes the same concepts but tuned for HA and resiliency
- [`ha/install.yaml`](): The same as intall.yaml but with multiple replicas for supported components.
- [`ha/namespace-install.yaml`](): The same as namespace-install.yaml but with multiple replicas for supported components.

## Core
- Argo CD core installation is primarily used to deploy Argo CD in headless mode. This type of installation is most suitable for cluster administrators who independently use Argo CD and don't need multi-tenancy features.
- This installation includes fewer components and easy to set up. The bundle does not include the API server or UI, and inatall the lightweight (non-HA) version of each component.

## Kustomize
- The Argo CD manifests can also be installed using Kustomize. It is recommended to include the manifest as a remote resource and apply additional customizations using Kustomize patches.

## Helm
- The Argo CD can be installed using Helm. The Helm chart is currently community maintained and available at `argo-helm/charts/argo-cd`.

### Installing Argo CD in Minikube
- Verify that the minikube is running and healthy
    ```
    $ minikube status
    🎉  minikube 1.37.0 is available! Download it: https://github.com/kubernetes/minikube/releases/tag/v1.37.0
    💡  To disable this notice, run: 'minikube config set WantUpdateNotification false'
    
    minikube
    type: Control Plane
    host: Stopped
    kubelet: Stopped
    apiserver: Stopped
    kubeconfig: Stopped
    ```
- Start the minikube if the cluster is down
    ```
    $ minikube start
    😄  minikube v1.33.1 on Darwin 26.1 (arm64)
    ✨  Using the docker driver based on existing profile
    👍  Starting "minikube" primary control-plane node in "minikube" cluster
    🚜  Pulling base image v0.0.44 ...
    🔄  Restarting existing docker container for "minikube" ...
    🐳  Preparing Kubernetes v1.30.0 on Docker 26.1.1 ...
    🔎  Verifying Kubernetes components...
    💡  After the addon is enabled, please run "minikube tunnel" and your ingress resources would be available at "127.0.0.1"
        ▪ Using image gcr.io/k8s-minikube/storage-provisioner:v5
        ▪ Using image registry.k8s.io/ingress-nginx/kube-webhook-certgen:v1.4.1
        ▪ Using image registry.k8s.io/ingress-nginx/kube-webhook-certgen:v1.4.1
        ▪ Using image registry.k8s.io/ingress-nginx/controller:v1.10.1
    🔎  Verifying ingress addon...
    🌟  Enabled addons: default-storageclass, storage-provisioner, ingress
    🏄  Done! kubectl is now configured to use "minikube" cluster and "default" namespace by default
    $ minikube status
    minikube
    type: Control Plane
    host: Running
    kubelet: Running
    apiserver: Running
    kubeconfig: Configured
    ```

- Create a kubernetes namespace called `argocd` and apply the argocd installation manifest.

    ```
    $ kubectl create namespace argocd
    namespace/argocd created
    
    $ kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
    customresourcedefinition.apiextensions.k8s.io/applications.argoproj.io created
    customresourcedefinition.apiextensions.k8s.io/applicationsets.argoproj.io created
    customresourcedefinition.apiextensions.k8s.io/appprojects.argoproj.io created
    serviceaccount/argocd-application-controller created
    serviceaccount/argocd-applicationset-controller created
    serviceaccount/argocd-dex-server created
    serviceaccount/argocd-notifications-controller created
    serviceaccount/argocd-redis created
    serviceaccount/argocd-repo-server created
    serviceaccount/argocd-server created
    role.rbac.authorization.k8s.io/argocd-application-controller created
    role.rbac.authorization.k8s.io/argocd-applicationset-controller created
    role.rbac.authorization.k8s.io/argocd-dex-server created
    role.rbac.authorization.k8s.io/argocd-notifications-controller created
    role.rbac.authorization.k8s.io/argocd-redis created
    role.rbac.authorization.k8s.io/argocd-server created
    clusterrole.rbac.authorization.k8s.io/argocd-application-controller created
    clusterrole.rbac.authorization.k8s.io/argocd-applicationset-controller created
    clusterrole.rbac.authorization.k8s.io/argocd-server created
    rolebinding.rbac.authorization.k8s.io/argocd-application-controller created
    rolebinding.rbac.authorization.k8s.io/argocd-applicationset-controller created
    rolebinding.rbac.authorization.k8s.io/argocd-dex-server created
    rolebinding.rbac.authorization.k8s.io/argocd-notifications-controller created
    rolebinding.rbac.authorization.k8s.io/argocd-redis created
    rolebinding.rbac.authorization.k8s.io/argocd-server created
    clusterrolebinding.rbac.authorization.k8s.io/argocd-application-controller created
    clusterrolebinding.rbac.authorization.k8s.io/argocd-applicationset-controller created
    clusterrolebinding.rbac.authorization.k8s.io/argocd-server created
    configmap/argocd-cm created
    configmap/argocd-cmd-params-cm created
    configmap/argocd-gpg-keys-cm created
    configmap/argocd-notifications-cm created
    configmap/argocd-rbac-cm created
    configmap/argocd-ssh-known-hosts-cm created
    configmap/argocd-tls-certs-cm created
    secret/argocd-notifications-secret created
    secret/argocd-secret created
    service/argocd-applicationset-controller created
    service/argocd-dex-server created
    service/argocd-metrics created
    service/argocd-notifications-controller-metrics created
    service/argocd-redis created
    service/argocd-repo-server created
    service/argocd-server created
    service/argocd-server-metrics created
    deployment.apps/argocd-applicationset-controller created
    deployment.apps/argocd-dex-server created
    deployment.apps/argocd-notifications-controller created
    deployment.apps/argocd-redis created
    deployment.apps/argocd-repo-server created
    deployment.apps/argocd-server created
    statefulset.apps/argocd-application-controller created
    networkpolicy.networking.k8s.io/argocd-application-controller-network-policy created
    networkpolicy.networking.k8s.io/argocd-applicationset-controller-network-policy created
    networkpolicy.networking.k8s.io/argocd-dex-server-network-policy created
    networkpolicy.networking.k8s.io/argocd-notifications-controller-network-policy created
    networkpolicy.networking.k8s.io/argocd-redis-network-policy created
    networkpolicy.networking.k8s.io/argocd-repo-server-network-policy created
    networkpolicy.networking.k8s.io/argocd-server-network-policy created
    ```
- Get the initial login credential for Web UI from kubernetes secret

    ```
    $ kubectl get secrets -n argocd
    NAME                          TYPE     DATA   AGE
    argocd-initial-admin-secret   Opaque   1      6s
    argocd-notifications-secret   Opaque   0      51s
    argocd-redis                  Opaque   1      9s
    argocd-secret                 Opaque   5      51s

    $ kubectl get secrets/argocd-initial-admin-secret -n argocd -o yaml
    apiVersion: v1
    data:
      password: SnRnUFZrWU5QLWlEcmFacg==
    kind: Secret
    metadata:
      creationTimestamp: "2026-01-22T00:21:16Z"
      name: argocd-initial-admin-secret
      namespace: argocd
      resourceVersion: "3407221"
      uid: a15c088e-28b5-4984-aa26-0d7ce11663e9
    type: Opaque
    ```
- Decode the base64 password in K8s secret `argocd-initial-admin-secret`

    ```
    echo "SnRnUFZrWU5QLWlEcmFacg==" | base64 -d
    JtgPVkYNP-iDraZr
    ```

- By default, argocd doesn't expose the services outside the cluster. To access the web-ui,
  - Patch the service type as `LoadBalancer` if you are in cloud environments
  - Use Ingress resource to route the traffic to the kubernetes service
  - Port Forward the service to your local machine to access the web ui.

    ```
    $ kubectl get svc -n argocd
    NAME                                      TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)                      AGE
    argocd-applicationset-controller          ClusterIP   10.109.83.119   <none>        7000/TCP,8080/TCP            3m45s
    argocd-dex-server                         ClusterIP   10.102.233.55   <none>        5556/TCP,5557/TCP,5558/TCP   3m45s
    argocd-metrics                            ClusterIP   10.111.116.94   <none>        8082/TCP                     3m45s
    argocd-notifications-controller-metrics   ClusterIP   10.104.81.16    <none>        9001/TCP                     3m45s
    argocd-redis                              ClusterIP   10.106.22.239   <none>        6379/TCP                     3m45s
    argocd-repo-server                        ClusterIP   10.106.94.33    <none>        8081/TCP,8084/TCP            3m45s
    argocd-server                             ClusterIP   10.97.213.83    <none>        80/TCP,443/TCP               3m45s
    argocd-server-metrics                     ClusterIP   10.102.54.93    <none>        8083/TCP                     3m45s
    
    $ kubectl port-forward svc/argocd-server 8000:443 -n argocd
    Forwarding from 127.0.0.1:8000 -> 8080
    Forwarding from [::1]:8000 -> 8080
    Handling connection for 8000
    Handling connection for 8000
    ```

- Access the web ui by accessing the URL `http://localhost:8000` from your browser in local machine. 
  - To access the dashboard, use the login credentials username: `admin` and password: `JtgPVkYNP-iDraZr`. FYI, the password is the one which we decoded from kubernetes secret.
    ![Argo CD Login Page](images/argocd-login-page.png)
    ![Argo CD Dashboard](images/argocd-dashboard.png)