# Tracing with Jaeger

With a distributed system, a single call to an app can jump through many hoops before reaching the actual service. 
A tracing system that can collect metrics on traffic between services can help debug issues. Jaeger is a distributed tracing system that works with Istio to showcase end to end tracing of a call in a service mesh.

During lab 3, we already enabled the Istio install to enable tracing for Jaeger, this installed jaeger components in the cluster.

To look at traces from the planespotter app, refresh the pages of planespotter app a couple of times. 

* Enable Jaeger proxy through Kubectl

Jaeger and its components are already deployed in the cluster under the namespace istio-system. Jaeger service is running locally within the cluster but does not have a public ingress defined. For the purpose of the lab, rather than having a public facing URL, we will use Kubernetes Proxy to map a port on our local system to Jaeger.

`kubectl port-forward -n istio-system $(kubectl get pod -n istio-system -l app=jaeger -o jsonpath='{.items[0].metadata.name}') 16686:16686 &`


* Point your browser to http://localhost:16686

* On the Jaeger home page, select istio-ingresgateway from the dropdown list in services, select all for 'operations' and select last hour for lookback and hit 'Find Traces'

You will see the HTTP requests you were accessing, along with a full trace of spans the request went through.
select one of the requests to expand and see more details, errors, logs, return status etc.




