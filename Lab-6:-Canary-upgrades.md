## Upgrading planespotter frontend app from version 1 to version 2


Let's say to test a cannery, you want 80% of the traffic to go to version 1 of the frontend and 20% to version 2. We can do that by adding a virtual service like below. We already have defined destination rules during the creation of the ingress gateway, the below service will route traffic to the planespotter-frontend, notice the host here mentioned the planespotter-frontend service.

Using Kubernetes autoscaler plus Istio a cannery rollout of version 1 and 2 can be automatically managed rather than having to control the ratio of pods in version 1 and version 2 by taking advantage of virtualservices.

Route 80% of the traffic to Version 1 and 20% traffic to version 2.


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

This may take a few minutes to take effect. 
