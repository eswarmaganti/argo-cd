# Deploying Helm Charts with Argo CD: A Step-by-Step Guide

### Introduction

In the previous posts, we explored how to install Argo CD and how Applications work in a GitOps workflow.
In this post, we will take the next step and deploy a real application using Helm and Argo CD.

Helm is one of the most widely used tools for packaging Kubernetes applications, and Argo CD provides native support to render and deploy Helm charts directly from Git or Helm repositories.

We will use a sample Helm chart that deploys a personal portfolio website using NGINX. Argo CD will pull the chart from Git, render the manifests, and continuously keep the application in sync with the Kubernetes cluster.

By the end of this guide, you will have a fully working Helm-based application deployed using Argo CD.


### How Argo CD Detects Tools
Argo CD supports multiple tools to generate Kubernetes manifests from a Git or Helm repository. These tools define how Argo CD should interpret your source before syncing it to the cluster.

### Supported Source Types
Argo CD can work with the following source formats:

- Helm charts – Templated Kubernetes manifests
- Kustomize applications – Overlay-based manifest customization
- Plain YAML directories – Raw Kubernetes manifests
- Jsonnet – Programmatic configuration language

These tools are defined under the `source` section of the Argo CD Application spec.

### Explicit Tool Configuration
You can explicitly tell Argo CD which tool to use by defining a block in the source section.

#### Helm

```yaml
helm:
  releaseName: <release>
```
This tells Argo CD to treat the source as a Helm chart and render it using Helm before deploying.

#### Directory (Plain YAML)

```yaml
directory:
  recursive: true
```
This tells Argo CD to treat the path as a plain directory containing Kubernetes YAML files.
If recursive is true, Argo CD will scan all subdirectories.

#### kustomize 
```yaml
kustomize:
  version: v3.5.4
```
This tells Argo CD to run kustomize build using the specified version.

### Automatic Tool Detection
If you do not explicitly define a tool, Argo CD will automatically detect it based on the files present in the repository:

| Tool | Files Found |
| ---- | ----------- |
| Helm | `Chart.yaml` |
| Kustomize | `kustomization.yaml`, `kustomization.yml`, or `Kustomization` |
| Plain Yaml | None of these above |

This means Argo CD is smart enough to infer the tool, but explicitly defining it is recommended for clarity and reliability.

### Helm Sources in Argo CD
Helm charts can be deployed from two sources

#### Helm Chart from a Git Repository
```yaml
source:
  path: <helm-chart-name>
  repoUrl: <git-repo-url>
  targetRevision: HEAD 
```
Here, Argo CD clones the git repository and renders the helm chart located at given path

#### Helm Chart from a Helm Repository
Use this when the chart is published in a Helm registry (like Bitnami or ArtifactHub):

```yaml
source:
  chart: <chart-name>
  repoUrl: <helm-chart-url>
  targetRevision: <chart-version>
```
In this case Argo CD directly pull the Chart from Helm Repository

### Helm Options in Argo CD
Argo CD provide several Helm specific options to control how Charts are rendered.

#### Release Name
```yaml
helm:
  releaseName: <release-name>
```
- Defines the Helm Chart release name
- By default, it will the same as Argo CD application name. 
- If set, it will override the default release name

#### Values Files

```yaml
helm:
  valueFiles:
    - values-default.yaml
    - values-prod.yaml
```
- By default, Helm uses the `values.yaml` file.
- We can override or merge multiple value files.
- They are applied in order, the last file overrides the first one

#### Helm Parameters
```yaml
helm:
  parameters:
    - name: "service.type"
      value: "LoadBalancer"
    - name: "image.tag"
      value: "2.0"
```
- Overrides individual Chart Values, useful for small overrides
- Equivalent to `--set` in Helm CLI

#### File Parameters

```yaml
helm:
  fileParameters:
    - name: config
      values: files/config.json
```
- Loads values from a file, useful when overriding the large or complex configurations

#### Values as a block

```yaml
helm:
  values: |
    service:
      type: NodePort
      ports:
        - name: http
          port: 80
          targetPort: 80
          protocol: LoadBalancer
      selector:
        app: nginx
```
- Defines the values inside the application manifest itself. Useful for quick overrides and demo environments

---

## Deploying a Helm Chart using Argo CD
In this section, we will deploy a Helm chart using Argo CD.
The Helm chart packages a personal portfolio website running on an NGINX web server.

We will use the following repository and branches:
- Git Repository: `https://github.com/eswarmaganti/portfolio-website.git`
- Chart Branch: `main`
- Argo CD Manifests Branch: `argocd`

Argo CD will pull the Helm chart from Git, render the Kubernetes manifests, and deploy them into our cluster.

To deploy the Helm Chart, we define an Argo CD application manifest

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: webapp
  namespace: argocd
spec:
  project: default
  destination:
    server: https://kubernetes.default.svc
    namespace: portfolio
  source:
    repoURL: https://github.com/eswarmaganti/portfolio-website.git
    targetRevision: main
    path: chart/nginx
    helm:
      releaseName: portfolio-website
      valueFiles:
        - values.yaml
      parameters:
        - name: "image.tag"
          value: "4"
  syncPolicy:
    syncOptions:
      - CreteNamespace=true
```
### Explanation of the manifest
#### Destination block
```yaml
destination:
    server: https://kubernetes.default.svc
    namespace: portfolio
```
This tells the Argo CD:
- Which cluster to deploy the Helm Chart
- Which namespace to deploy the Helm Chart
Since Argo CD runs inside the cluster `https://kubernetes.default.svc` refers to the same cluster.

#### Source block
```yaml
source:
    repoURL: https://github.com/eswarmaganti/portfolio-website.git
    targetRevision: main
    path: chart/nginx
```
This tells the Argo CD:
- Which Git repository to pull the Helm Chart from
- Which branch or tag to use
- The path where the helm chart is located in the Repo


### Create the DockerHub Secret
- Before deploying our Argo CD application, we need to create a secret which is used to authenticate to pull the image from DockerHub by our kubernetes deployment.
- I don't want to expose my DockerHub credentials so I'm manually creating it in the cluster. In production environments, we can create it manually by overriding the fields in  `values.yaml` file.

```bash
$ kubectl create secret docker-registry dockerhub-secret \
  --docker-server=https://index.docker.io/v1/ \
  --docker-username=<DOCKERHUB_USERNAME> \
  --docker-password=<DOCKERHUB_PASSWORD> \
  --docker-email=<DOCKERHUB_EMAIL_ADDRESS> \
  -n portfolio

```

- Validate whether the secret is created or not.

```bash
$ kubectl get secret -n portfolio
NAME               TYPE                             DATA   AGE
dockerhub-secret   kubernetes.io/dockerconfigjson   1      8s
```

### Deploy the Application

Create the Argo CD Application using kubectl 

```bash
kubectl apply -n argocd -f https://raw.githubusercontent.com/eswarmaganti/portfolio-website/argocd/application.yaml 

application.argoproj.io/portfolio created
```
Once created our application will appear in Argo CD dashboard, with sync status as *OutOfSync*

  ![Portfilio Application OOS](images/portfolio-OOS.png)


### Sync the Application
Argo CD application created successfully in previous step, Now we will sync the application to get all the Kubernetes resources created.

```bash
$ argocd app sync portfolio
TIMESTAMP                  GROUP                    KIND       NAMESPACE                  NAME       STATUS    HEALTH        HOOK  MESSAGE
2026-01-30T08:05:59+05:30                        Service       portfolio  portfolio-website-nginx  OutOfSync  Missing              
2026-01-30T08:05:59+05:30                     ServiceAccount   portfolio  docker-service-account   OutOfSync  Missing              
2026-01-30T08:05:59+05:30   apps              Deployment       portfolio  portfolio-website-nginx  OutOfSync  Missing              
2026-01-30T08:05:59+05:30  cert-manager.io    Certificate      portfolio        nginx-tls-cert     OutOfSync  Missing              
2026-01-30T08:05:59+05:30  cert-manager.io    ClusterIssuer               self-signed-cert-issuer  OutOfSync  Missing              
2026-01-30T08:05:59+05:30  networking.k8s.io     Ingress       portfolio  portfolio-website-nginx  OutOfSync  Missing              
2026-01-30T08:05:59+05:30            Service       portfolio  portfolio-website-nginx    Synced  Healthy              
2026-01-30T08:05:59+05:30         ServiceAccount   portfolio  docker-service-account     Synced  Missing              
2026-01-30T08:06:00+05:30   apps  Deployment   portfolio  portfolio-website-nginx    Synced  Progressing              
2026-01-30T08:06:00+05:30                        Service       portfolio  portfolio-website-nginx    Synced   Healthy                  service/portfolio-website-nginx created
2026-01-30T08:06:00+05:30   apps              Deployment       portfolio  portfolio-website-nginx    Synced   Progressing              deployment.apps/portfolio-website-nginx created
2026-01-30T08:06:00+05:30  networking.k8s.io     Ingress       portfolio  portfolio-website-nginx  OutOfSync  Progressing              ingress.networking.k8s.io/portfolio-website-nginx created
2026-01-30T08:06:00+05:30  cert-manager.io    Certificate      portfolio        nginx-tls-cert     OutOfSync  Progressing              certificate.cert-manager.io/nginx-tls-cert created
2026-01-30T08:06:00+05:30  cert-manager.io    ClusterIssuer    portfolio  self-signed-cert-issuer   Running    Synced                  clusterissuer.cert-manager.io/self-signed-cert-issuer created
2026-01-30T08:06:00+05:30                     ServiceAccount   portfolio  docker-service-account     Synced   Missing                  serviceaccount/docker-service-account created
2026-01-30T08:06:00+05:30  networking.k8s.io     Ingress    portfolio  portfolio-website-nginx    Synced  Progressing              ingress.networking.k8s.io/portfolio-website-nginx created
2026-01-30T08:06:00+05:30  cert-manager.io    Certificate   portfolio        nginx-tls-cert       Synced  Progressing              certificate.cert-manager.io/nginx-tls-cert created

Name:               argocd/portfolio
Project:            default
Server:             https://kubernetes.default.svc
Namespace:          portfolio
URL:                https://localhost:8000/applications/portfolio
Source:
- Repo:             https://github.com/eswarmaganti/portfolio-website.git
  Target:           main
  Path:             chart/nginx
  Helm Values:      values.yaml
SyncWindow:         Sync Allowed
Sync Policy:        Manual
Sync Status:        Synced to main (6e4af54)
Health Status:      Progressing

Operation:          Sync
Sync Revision:      6e4af54cb90de1437b2ceda9f69f07fea144e111
Phase:              Succeeded
Start:              2026-01-30 08:05:59 +0530 IST
Finished:           2026-01-30 08:06:00 +0530 IST
Duration:           1s
Message:            successfully synced (all tasks run)

GROUP              KIND            NAMESPACE  NAME                     STATUS   HEALTH       HOOK  MESSAGE
                   ServiceAccount  portfolio  docker-service-account   Synced                      serviceaccount/docker-service-account created
                   Service         portfolio  portfolio-website-nginx  Synced   Healthy            service/portfolio-website-nginx created
apps               Deployment      portfolio  portfolio-website-nginx  Synced   Progressing        deployment.apps/portfolio-website-nginx created
networking.k8s.io  Ingress         portfolio  portfolio-website-nginx  Synced   Progressing        ingress.networking.k8s.io/portfolio-website-nginx created
cert-manager.io    Certificate     portfolio  nginx-tls-cert           Synced   Healthy            certificate.cert-manager.io/nginx-tls-cert created
cert-manager.io    ClusterIssuer   portfolio  self-signed-cert-issuer  Running  Synced             clusterissuer.cert-manager.io/self-signed-cert-issuer created
cert-manager.io    ClusterIssuer              self-signed-cert-issuer  Synced   Healthy            
kubectl get all -n portfolio
NAME                                          READY   STATUS    RESTARTS   AGE
pod/portfolio-website-nginx-776d5d5b6-9hd26   0/1     Running   0          21s

NAME                              TYPE       CLUSTER-IP      EXTERNAL-IP   PORT(S)         AGE
service/portfolio-website-nginx   NodePort   10.99.180.133   <none>        443:32639/TCP   21s

NAME                                      READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/portfolio-website-nginx   0/1     1            0           21s

NAME                                                DESIRED   CURRENT   READY   AGE
replicaset.apps/portfolio-website-nginx-776d5d5b6   1         1         0       21s
```

Once the sync is completed successfully, The Application status will be *Healthy* and sync status will be *Synced*

![Portfolio Application Healthy](images/portfolio-app-healthy.png)

### Verify Resources and Pod Logs
Use the kubectl commandline to verify the resources created and the nginx webserver pod logs.

```bash
$ kubectl get all -n portfolio
NAME                                          READY   STATUS    RESTARTS   AGE
pod/portfolio-website-nginx-776d5d5b6-9hd26   1/1     Running   0          89s

NAME                              TYPE       CLUSTER-IP      EXTERNAL-IP   PORT(S)         AGE
service/portfolio-website-nginx   NodePort   10.99.180.133   <none>        443:32639/TCP   89s

NAME                                      READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/portfolio-website-nginx   1/1     1            1           89s

NAME                                                DESIRED   CURRENT   READY   AGE
replicaset.apps/portfolio-website-nginx-776d5d5b6   1         1         1       89s
```


```bash
$ kubectl logs pod/portfolio-website-nginx-776d5d5b6-9hd26 -n portfolio
/docker-entrypoint.sh: /docker-entrypoint.d/ is not empty, will attempt to perform configuration
/docker-entrypoint.sh: Looking for shell scripts in /docker-entrypoint.d/
/docker-entrypoint.sh: Launching /docker-entrypoint.d/10-listen-on-ipv6-by-default.sh
10-listen-on-ipv6-by-default.sh: info: can not modify /etc/nginx/conf.d/default.conf (read-only file system?)
/docker-entrypoint.sh: Sourcing /docker-entrypoint.d/15-local-resolvers.envsh
/docker-entrypoint.sh: Launching /docker-entrypoint.d/20-envsubst-on-templates.sh
/docker-entrypoint.sh: Launching /docker-entrypoint.d/30-tune-worker-processes.sh
/docker-entrypoint.sh: Configuration complete; ready for start up
10.244.0.1 - - [30/Jan/2026:02:36:20 +0000] "GET / HTTP/1.1" 200 7504 "-" "kube-probe/1.30"
10.244.0.1 - - [30/Jan/2026:02:36:20 +0000] "GET / HTTP/1.1" 200 7504 "-" "kube-probe/1.30"
10.244.0.1 - - [30/Jan/2026:02:36:30 +0000] "GET / HTTP/1.1" 200 7504 "-" "kube-probe/1.30"
10.244.0.1 - - [30/Jan/2026:02:36:30 +0000] "GET / HTTP/1.1" 200 7504 "-" "kube-probe/1.30"
10.244.0.1 - - [30/Jan/2026:02:36:40 +0000] "GET / HTTP/1.1" 200 7504 "-" "kube-probe/1.30"
10.244.0.1 - - [30/Jan/2026:02:36:40 +0000] "GET / HTTP/1.1" 200 7504 "-" "kube-probe/1.30"
10.244.0.1 - - [30/Jan/2026:02:36:50 +0000] "GET / HTTP/1.1" 200 7504 "-" "kube-probe/1.30"
10.244.0.1 - - [30/Jan/2026:02:36:50 +0000] "GET / HTTP/1.1" 200 7504 "-" "kube-probe/1.30"
10.244.0.1 - - [30/Jan/2026:02:37:00 +0000] "GET / HTTP/1.1" 200 7504 "-" "kube-probe/1.30"
10.244.0.1 - - [30/Jan/2026:02:37:00 +0000] "GET / HTTP/1.1" 200 7504 "-" "kube-probe/1.30"

```

### Access the Application
Use the minikube tunnel to access the application from local machine. The browser warning is expected as we use self signed TLS certificate.

```bash
$ minikube tunnel
✅  Tunnel successfully started

📌  NOTE: Please do not close this terminal as this process must stay alive for the tunnel to be accessible ...

❗  The service/ingress portfolio-website-nginx requires privileged ports to be exposed: [80 443]
🔑  sudo permission will be asked for it.
🏃  Starting tunnel for service portfolio-website-nginx.
Password:
```

Access the application using the domain name `portfolio.eswarmaganti.local` in your browser.

  ![Portfolio Web Page](images/portfolio-webpage.png)


### Conclusion

You have now successfully deployed a Helm chart using Argo CD and verified that the application is running inside your Kubernetes cluster.

This walkthrough demonstrated how Argo CD renders Helm charts, applies Kubernetes resources, tracks health, and reconciles changes automatically. It also showed how Git becomes the single source of truth for your application configuration.

In the next post, we’ll explore how Argo CD Projects help define boundaries and access control for teams and environments.

Thanks for reading — and happy GitOps-ing! 🚀