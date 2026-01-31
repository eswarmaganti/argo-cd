# Application in Argo CD

## What is an Argo CD Application?
- These manifests describe:
    - What resources should exist (Deployments, Services, ConfigMaps, etc. )
    - Where they should be deployed (Which cluster and namespace)
    - How Argo CD should keep the live cluster state in sync with the desired state in Git.
- Rather than applying YAML files manually, Argo CD continuously compares the desired state in your Git repository with the actual state running in the cluster.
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
- `destination`: If you refer to an external cluster by name (registered with Argo CD), you don’t need to provide the API server URL. But if you provide both, Argo CD will throw an error. (This behavior comes from how Argo CD resolves cluster references internally.) In Argo CD, an **Application** is the core abstraction used to manage deployments. It represents a *logical group of Kubernetes manifests* that define how an application should be deployed and maintained.
-

## Sample Application Manifest Explained
- A minimal application spec is as follows:
    
    ```yaml
    apiVersion: argoproj.io/v1alpha1
    kind: Application
    metadata:
      name: web-app       # logical name of the Argo CD application
      namespace: argocd   # must be in the same namespace where Argo CD runs
    spec:
      project: default    # This associates the Application with an Argo CD Project, 
                          # which controls policies for allowed repos, clusters, and namespaces.
      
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
## Deploying an Application in Argo CD

- Creating an Argo CD application to deploy a nginx web server
  - The argo cd application yaml manifest is present in the repo: `https://github.com/eswarmaganti/k8s-nginx.git` under branch `argocd`.

    ```
    $ kubectl apply -n argocd -f https://raw.githubusercontent.com/eswarmaganti/k8s-nginx/argocd/application.yaml
    application.argoproj.io/webapp created
    
    $ kubectl get application -n argocd
    NAME     SYNC STATUS   HEALTH STATUS
    webapp   OutOfSync     Missing
    ```
  - The application created successfully, and we can see the Sync Status as `OutOfSync`
  - When you first create the application, Argo CD often shows OutOfSync because the live cluster doesn’t have the resources yet. This is expected until you sync the app manually or use an automated sync policy.
    ![argocd-application.png](images/argocd-application.png)
    ![webapp-argocd-application.png](images/webapp-argocd-application.png)
## Syncing and Monitoring the Application

- In the above step Argo CD project is created successfully. Now we have to sync the application to get the Kubernetes resources created in the cluster.
- We have two options to sync the Argo CD application:
  - Manual sync
    - We can manually sync the application to deploy the changes to the Kubernetes cluster by clicking on the Sync button.
  - Auto Sync
    - We can configure automatic sync & pruning using `syncPolicy` under Argo CD application manifest so that Argo CD keeps the live state in sync automatically and deletes removed manifests.

      ```yaml
      syncPolicy:
        automated:
          prune: true
          selfHeal: true
      ```


- Click on the `Sync` button on the top of the application to sync the application. If the namespace the application to be deployed is not created yet in the cluster, we can use the option to create namespace on the fly by argocd during the sync.
    ![manual-sync.png](images/manual-sync.png)
- Once the project is synced successfully, we can see the application health status as `Healthy`.


    ![application-synced.png](images/application-synced.png)

## Accessing the target nginx application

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


## Creating Argo CD applications using `argocd` CLI

- Install the argocd cli in your local machine ([Installation Docs](https://argo-cd.readthedocs.io/en/stable/cli_installation/))
- login to argocd using cli
    ```
    $ argocd login localhost:8000
    WARNING: server certificate had error: error creating connection: tls: failed to verify certificate: x509: certificate signed by unknown authority. Proceed insecurely (y/n)? y
    Username: admin
    Password: 
    'admin:login' logged in successfully
    Context 'localhost:8000' updated
    ```

- Verify what are all applications are currently running

    ```
    NAME            CLUSTER                         NAMESPACE  PROJECT  STATUS     HEALTH   SYNCPOLICY  CONDITIONS                REPO                                           PATH  TARGET
    argocd/webapp   https://kubernetes.default.svc  app        default  Synced     Healthy  Manual      <none>                    https://github.com/eswarmaganti/k8s-nginx.git  .     main
    ```

- Create a new application using argocd cli

    ```
    $ argocd app create webapp2 \
    --repo  https://github.com/eswarmaganti/k8s-nginx.git \
    --revision main \
    --path . \
    --dest-server https://kubernetes.default.svc \
    --dest-namespace app2 \
    --sync-option CreateNamespace=true
    application 'webapp2' created
    ```

- List the applications currently running
    ```
    $ argocd app list
    NAME            CLUSTER                         NAMESPACE  PROJECT  STATUS     HEALTH   SYNCPOLICY  CONDITIONS                REPO                                           PATH  TARGET
    argocd/webapp   https://kubernetes.default.svc  app        default  Synced     Healthy  Manual      <none>                    https://github.com/eswarmaganti/k8s-nginx.git  .     main
    argocd/webapp2  https://kubernetes.default.svc  app2       default  OutOfSync  Healthy  Manual      SharedResourceWarning(2)  https://github.com/eswarmaganti/k8s-nginx.git  .     main
    ```
- Our application is created successfully, Now we need to sync the application

    ```
    $ argocd app sync webapp2
    TIMESTAMP                  GROUP        KIND   NAMESPACE                  NAME    STATUS    HEALTH        HOOK  MESSAGE
    2026-01-27T06:37:25+05:30            Service        app2                 nginx  OutOfSync  Missing              
    2026-01-27T06:37:25+05:30   apps  Deployment        app2             nginx-app  OutOfSync  Missing              
    2026-01-27T06:37:26+05:30            Service        app2                 nginx  OutOfSync  Missing              service/nginx created
    2026-01-27T06:37:26+05:30   apps  Deployment        app2             nginx-app  OutOfSync  Missing              deployment.apps/nginx-app created
    
    Name:               argocd/webapp2
    Project:            default
    Server:             https://kubernetes.default.svc
    Namespace:          app2
    URL:                https://localhost:8000/applications/webapp2
    Source:
    - Repo:             https://github.com/eswarmaganti/k8s-nginx.git
      Target:           main
      Path:             .
    SyncWindow:         Sync Allowed
    Sync Policy:        Manual
    Sync Status:        Synced to main (507ecd4)
    Health Status:      Progressing
    
    Operation:          Sync
    Sync Revision:      507ecd4d291703c601f8d249e7f44ff22f1b2449
    Phase:              Succeeded
    Start:              2026-01-27 06:37:25 +0530 IST
    Finished:           2026-01-27 06:37:25 +0530 IST
    Duration:           0s
    Message:            successfully synced (all tasks run)
    
    GROUP  KIND        NAMESPACE  NAME       STATUS  HEALTH       HOOK  MESSAGE
           Service     app2       nginx      Synced  Healthy            service/nginx created
    apps   Deployment  app2       nginx-app  Synced  Progressing        deployment.apps/nginx-app created
    ```
- Verify the Kubernetes resource status

    ```
    $ kubectl get all -n app2
    NAME                             READY   STATUS    RESTARTS   AGE
    pod/nginx-app-578b6698c8-pqrp9   1/1     Running   0          39s
    pod/nginx-app-578b6698c8-x6n44   1/1     Running   0          39s
    
    NAME            TYPE       CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE
    service/nginx   NodePort   10.103.219.143   <none>        80:32251/TCP   39s
    
    NAME                        READY   UP-TO-DATE   AVAILABLE   AGE
    deployment.apps/nginx-app   2/2     2            2           39s
    
    NAME                                   DESIRED   CURRENT   READY   AGE
    replicaset.apps/nginx-app-578b6698c8   2         2         2       39s
    ```
    ![argocd-webapp2.png](images/argocd-webapp2.png)

## What happens when the target namespace is deleted

```
$ kubectl delete namespace/app
namespace "app" deleted

$ kubectl get all -n app
No resources found in app namespace.
```

- We can see the application status of our webapp application in Argo CD dashboard is `Missing`. Which means the resources are running in cluster but still defines in Git, once synced the Argo CD will recreate it.

    ![namespace-issue.png](images/namespace-issue.png)
- We can resolve this issue just by syncing the application directly from argo cd dashboard. Then the Argo CD will redeploy our nginx webserver to the cluster. 
- Once the sync is successful, you can find all the Kubernetes resources are being created in the cluster.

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