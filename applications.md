# Applications in Argo CD

## What is an application in Argo CD?
- In Argo CD, an **Application** is the core abstraction used to manage deployments. It represents a *logical group of Kubernetes manifests* that define how an application should be deployed and maintained.
- These manifests describe:
  - What resources should exist (Deployments, Services, ConfigMaps, etc. )
  - Where they should be deployed (Which cluster and namespace)
  - How Argo CD should keep the live cluster state in sync with the desired state in Git.
- Rater than applying YAML files manually, Argo CD continuously compares the desired state in your Git repository with the actual state running in the cluster.
- If it detects any drift, it can automatically or manually bring the cluster back to the desired state - this is the essence of GitOps.
- An Argo CD application is not limited to plain YAML files. It can be created from different configuration management tools such as:
  - **Helm** - for parametrized and templated Kubernetes manifests.
  - **Kustomize**: for overlay-based configuration management
  - **Jsonnet**: for programmable configuration
  - **Plain YAML / directories**: for raw kubernetes manifests.
- Argo CD applications can target:
  - The same kubernetes cluster where Argo CD itself is running (in-cluster deployments), or
  - One or more external clusters, making Argo CD a centralized control plane for managing deployments across multiple environments (dev, staging, production)

- The Application  CRD is the Kubernetes resource object representing a deployed application instance in an environment. It is defined by two key pieces of information:
- `source` : reference to the desired state in Git (repository, revision, path, environment)
- `destination`: reference to the target cluster and namespace. For the cluster once of the server or name can be used, but not both (which will result in an error). Under the hood when the server is missing, it is calculated based on the name and used for any operations.

- A minimal application spec is as follows:
    
    ```yaml
    apiVersion: argoproj.io/v1alpha1
    kind: Application
    metadata:
      name: web-app       # logical name of the Argo CD application
      namespace: argocd   # must be in the same namespace where Argo CD runs
    spec:
      project: default    # AppProject this application belongs to (RBAC & policy scope)
      
      source:             # Defines where Argo CD fetches the desired state from
        repoURL: https://github.com/eswarmaganti/k8s-nginx.git  
                          # git repository containing K8s manifests
        targetRevision: HEAD 
                          # Git branch, tag or commit 
        path: .           # folder inside the repo where manifests exist
      
      destination:        # Defines where the app will be deployed
        server: https://kubernetes.default.svc
                          # Kubernetes API server:
                          # - In-cluster: https://kubernetes.default.svc
                          # - External cluster: use its API endpoints
        namespace: app    # Namespace where resources will be created
    ```
- Creating an Argo CD application to deploy a nginx web server
  - The argo cd application yaml manifest is present in the repo: `https://github.com/eswarmaganti/k8s-nginx.git` under branch `argocd`.

    ```
    $ kubectl apply -n argocd -f https://raw.githubusercontent.com/eswarmaganti/k8s-nginx/argocd/application.yaml
    application.argoproj.io/webapp created
    
    $ kubectl get application -n argocd
    NAME     SYNC STATUS   HEALTH STATUS
    webapp   OutOfSync     Missing
    ```

- The Argo CD project is created successfully, as we didn't mention how to sync the application, we need to sync the application manually.
![argocd-application.png](images/argocd-application.png)
![webapp-argocd-application.png](images/webapp-argocd-application.png)
- Click on the `Sync` button on the top of the application to sync the application. If the namespace the application to be deployed is not created yet in the cluster, we can use the option to create namespace on the fly by argocd during the sync.
![manual-sync.png](images/manual-sync.png)
- Once the project is synced successfully, we can see the application health status as `Healthy`

![application-synced.png](images/application-synced.png)

- We can access the nginx webserver page by port forwarding the service to our local machine

```
$ kubectl get svc -n app
NAME    TYPE       CLUSTER-IP     EXTERNAL-IP   PORT(S)        AGE
nginx   NodePort   10.96.180.63   <none>        80:30990/TCP   4m3s

$ kubectl port-forward svc/nginx 8100:80 -n app
Forwarding from 127.0.0.1:8100 -> 80
Forwarding from [::1]:8100 -> 80
Handling connection for 8100
```
- If you type `http://localhost:8100` in your browser address bar, you can access the nginx homepage.
  ![nginx-page.png](images/nginx-page.png)


### Scenario: What if someone accidentally deleted the application namespace

```
$ kubectl delete namespace/app
namespace "app" deleted

$ kubectl get all -n app
No resources found in app namespace.
```

- We can see the application status of our webapp application in Argo CD dashboard is `Missing`

![namespace-issue.png](images/namespace-issue.png)
- We can resolve this issue just by syncing the application directly from argo cd dashboard. Then the Argo CD will redeploy our nginx webserver to the cluster. 
- Once the sync is successful, you can find all the kubernetes resources are being created in the cluster.

```
$ kubectl get all -n app
NAME                             READY   STATUS    RESTARTS   AGE
pod/nginx-app-578b6698c8-crwck   1/1     Running   0          12s
pod/nginx-app-578b6698c8-hkgxc   1/1     Running   0          12s

NAME            TYPE       CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
service/nginx   NodePort   10.103.58.179   <none>        80:31712/TCP   13s

NAME                        READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/nginx-app   2/2     2            2           12s

NAME                                   DESIRED   CURRENT   READY   AGE
replicaset.apps/nginx-app-578b6698c8   2         2         2       12s
```