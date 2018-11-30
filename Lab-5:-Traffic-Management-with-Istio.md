# Managing Service Mesh Traffic with Istio

Istio is now actively monitoring the traffic within the service mesh. With the help of the Ingress gateway and the Envoy proxy, traffic flow within the mesh can be managed very easily.

## Managing CSS with Istio Ingress
If you go the webpage of the planespotter frontend page ( ingress_URL/index.html), you will notice you do see the application, but the application does not have any styling, this is because the virtual service we created does not allow any traffic through the service mesh except the below matches:

- match:
    - uri:
        exact: /index.html
    - uri:
        exact: /registry.html
    - uri:
        exact: /details.html
    - uri:
        exact: /health.html
    - uri:
        exact: /contact.html


The application is architected to have all styling /static files for the website to be in the /style folder on the frontend service. To allow incoming traffic to use CSS, we need to explicitly allow the traffic into the service mesh. We can do so by creating a virtual service that will allow the traffic my matching the prefix to /static folder

 - uri:
        prefix: /static

* Enable CSS for the planespotter to be allowed access

`kubectl apply -f https://raw.githubusercontent.com/Boskey/planespotter/master/kubernetes/planespotter-virtualservice-css.yaml -n planespotter`

Now, refresh your web browser a couple of times to the frontend page, you will start seeing the CSS associated with the frontend.

## A/B Testing

Let's say we want to update the frontend app and change the 'Contacts' page to 'Feedback' to conduct an A/B test.
With the help of Istio Ingress gateway, Envoy Proxy, and Kubernetes Services we can quickly deploy version 2 
To do so, a couple of things to be kept in mind:

1. Ensure that the Kubernetes deployment yaml for version 2 has the same 'app' labels as version 1. This way Istio will route traffic to the same Kubernetes Service (frontend) and Kubernetes will forward the traffic to all the pods whether or not they are on version 1 or version 2 based on the 'app' label.

for e.g: 
~~~~
 matchLabels:
      app: planespotter-frontend
  template:
    metadata:
      labels:
        app: planespotter-frontend
        tier: frontend
        version: v2
~~~~

2. When version 2 of the frontend gets deployed, ensure that the pods have sidecar proxy deployed

Let's begin by deploying version 2 of the frontend

`kubectl apply -f https://raw.githubusercontent.com/Boskey/planespotter/master/kubernetes/frontend-deployment-v2.yaml -n planespotter`

Ensure you see both version one and version in the cluster

`kubectl get pods -n planespotter`

This will deploy the version 2 of the frontend app, however, if you refresh your browser to the contacts page of the app you won't see version 2 being reflected there, this is because we haven't yet added the sidecar envoy proxy to the new deployment. 

Using Istioctl deploy inject envoy proxy pods to version2 of the frontend.

`kubectl apply -f <(istioctl kube-inject -f https://raw.githubusercontent.com/istio/istio/release-1.0/samples/bookinfo/platform/kube/bookinfo.yaml) -n planespotter`


Now refresh your browser to the application URL (ingress_URL/contacts.html) a couple of times, after a couple of tries, you should start seeing 'Feedback' page as part of the version 2 update. Refresh the page once more and you will see the 'Contacts' page as well.

## Managing 80/20 traffic

Let's say for some reason, you want 80% of the traffic to go to version 1 of the frontend and 20% to version 2. We can do that by adding a virtual service like below. We already have defined destination rules during the creation of the ingress gateway, the below service will route traffic to the planespotter-frontend, notice the host here mentione the planespotter-frontend service.

~~~~
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: planespotter-frontend8020
spec:
  hosts:
  - planespotter-frontend
  http:
  - route:
    - destination:
        host: planespotter-frontend
        subset: v2
      weight: 20
    - destination:
        host: planespotter-frontend
        subset: v1
      weight: 80
~~~~

Apply the new virtual service

`kubectl apply -f https://raw.githubusercontent.com/Boskey/planespotter/master/kubernetes/planespotter-frontend-80-20.yaml -n planespotter`

Ensure the service is created 

`kubectl get virtualservices -n planespotter`

Now refresh your browser a couple of times, you will notice v1 of the frontend (which is the Contacts page) visible more version 2 ( which is the feedback page)


