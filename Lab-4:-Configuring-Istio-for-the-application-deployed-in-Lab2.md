# Configure Istio to manage the services /mesh created by the Planespotter Application.

By now we have installed Istio control plane and its components on the Kubernetes Cluster. However, at this point, Istio isn't observing or monitoring any services deployed in the cluster yet. This is because we need to let Istio know which services to monitor. This can be done in two ways, either we let Istio monitor services manually on a namespace basis, or, we can enable Istio to monitor a specific namespace for all the services that are currently running and future services that might get deployed. Either way, when Istio is asked to monitor a service it will start to deploy its Envoy sidecar proxy alongside each and every pod that consists of the service. The Envoy proxy is interpreting all the traffic flow and will also implement policies that we define for this service mesh.

* Enable namespace planespotter to allow Envoy side car injection

`kubectl label namespace planespotter istio-injection=enabled`
* Enable Istio to inject Envoy Pods in Planespotter app

`kubectl get deployment -n planespotter -o yaml | istioctl kube-inject -f - | kubectl apply -f -`

* Create the Plane Spotter Gateway.

So far, all the planespotter services are accessible from within the cluster, to access planespotter app from outside the cluster we need to expose the service through a gateway. Since we want the application to be managed bu Istio as well, we use Istio Ingress gateway to publish the planespotter frontend service.


* Create planespotter-frontend gateway using Istio Ingress and a Virtual Service to allow incoming traffic to all the services.

kubectl apply -f https://raw.githubusercontent.com/Boskey/planespotter/master/kubernetes/planespotter-ingress-gateway.yaml -n planespotter



