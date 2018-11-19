# Deploy Plane Spotter App

We will be using the Plane Spotter app for the next set of Labs

## Overview of App
Now that we have a Kubernetes cluster, let's look at the magic of Kubernetes by deploying an application. For this exercise we will be using an app called 'planespotter' developed by the very talented @yfauser [here](https://github.com/yfauser/planespotter). Planespotter essentially lets you query Aircraft data from FAA. It has the following components
1. Front-end: User interface to take queries and showcase results
2. API App server: to retrieve data from DB
3. MySQL DB: Stores Aircraft registration data from FAA
4. Redis-server: Memory cache server to fetch data of Aircrafts currently airborne

### Explore the YAML files that will be used for the deployments. For example look at the front-end deployment YAML file to see how many pods and replicas the deployment YAML has specified.

The deployment YAML for planespotter-frontend has specified 2 replica sets, hence post-deployment you should see two pods deployed for the frontend app. Similarly, take a note of the labels the frontend service has been allocated. These labels will be used to build the frontend  Virtual Service on the Istio Ingress Gateway when we expose the app. The traffic is routed via the Ingress gateway to the micro-services and eventually to application pods via labels, hence there is no need to mess with IP addresses, hostnames etc!

Go ahead, take a look at the planespotter deployment YAML here! https://github.com/Boskey/planespotter/blob/master/kubernetes/frontend-deployment_all_k8s.yaml

## Deployment Procedure

With Kubernetes, each component needed for the app is defined in the deployment YAML. The deployment YAML identifies the base container image, the dependencies needed from the infrastructure etc. The yaml files also create an API service that frontends the component-pod.

1. Create namespace "planespotter" and use that namespace as the default

`kubectl create ns planespotter`

`kubectl config set-context kubernetes-admin@kubernetes --namespace planespotter`

This will create a private namespace for us to deploy all the application components into.
Verify your namespace has been created

`kubectl get namespaces`

You should see the planespotter namespace created along with others like vke-system, kube-system etc.

2. Create a persistent volume claim for mysql

`kubectl create -f https://raw.githubusercontent.com/Boskey/planespotter/master/kubernetes/mysql_claim.yaml`

The above command will generate a persistent volume claim needed to store data for the MySQL server, this claim will generate a 2 GB volume which is derived from a storage class "Default" pre-provisioned at the cluster.

Explore the YAML file to see what will be claimed, the volume type, the amount of storage needed etc. The file is here

https://github.com/Boskey/planespotter/blob/master/kubernetes/mysql_claim.yaml

Verify the persistent volume has been generated.
 
`kubectl get pv`

3. Deploy the MySQL Pod

`kubectl create -f https://raw.githubusercontent.com/Boskey/planespotter/master/kubernetes/mysql_pod.yaml`

This will deploy a MySQL server which will utilize the Persistent Volume created in the above step. 
Verify the MySQL server app has been deployed

`kubectl get pods --namespace planespotter`

You should see pods created with name MySQL.

4. Deploy the App-Server Pod 

`kubectl create -f https://raw.githubusercontent.com/Boskey/planespotter/master/kubernetes/app-server-deployment_all_k8s.yaml`


5. Deploy the Frontend

`kubectl create -f https://raw.githubusercontent.com/Boskey/planespotter/master/kubernetes/frontend-deployment_all_k8s.yaml`

6. Deploy Redis and the ADSB Sync Service

`kubectl create -f https://raw.githubusercontent.com/Boskey/planespotter/master/kubernetes/redis_and_adsb_sync_all_k8s.yaml`

Verify all the pods needed for front-end, Redis, DBC Sync services and App server have been deployed.

`kubectl get pods --namespace planespotter`

**Planespotter app is now deployed and running!**


When we were deploying the various app components ( micro-services) needed for planespotter, we were also building services for each component. The service creation is necessary so that the pods associated with each component can talk to each other. The service binds ports needed for the app component to the cluster's internal Pod network. (Similar to SNAT/DNAT)

Check all the services that were created for each component. You can also explore the YAML file to see how the services were specified.

`kubectl get services --namespace planespotter`

You should see a service created for each component, like MySQL, frontend, app-server etc. Also, note the Type of service, each one is a "Cluster IP" type with NO External-IP allocated to them.


A freshly deployed app based on 4 micro-services is ready! However this app is still internal to the cluster, we can expose the frontend service of the app using a Load balancer type service, however, if you want to manage your application using a service mesh, the front end needs to be exposed using an Ingress gateway that the service mesh control plane understands. 




