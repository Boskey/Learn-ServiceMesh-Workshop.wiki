# Install Istio

Istio is a very popular service mesh control plane software, it's an opensource software. The deployment of Istio will deploy control plane elements needed to manage a service mesh as well as the data plane elements like Envoy.

### Prerequisites
* Install and Initialize Helm, Istio has a standard Helm chart that we will use ( we will change some of the nordports defined in the standard chart to map to the ones VMware Cloud PKS allows)

* To install Helm
On MacOS,
`brew install kubernetes-helm`
* For Windows,
`choco install kubernetes-helm`
* For Linux,
`sudo snap install helm --classic`

If you do not use any of the package managers used above, you can install Helm from source, see instructions on the page below to install Helm from source.

[Install Helm from Source](https://docs.helm.sh/using_helm/#installing-helm)

* Initialize Tiller

`helm init`

Note: Helm will take a couple of minutes to initialize Tiller in Kubernetes cluster.

## Download Istio

* Download Istio tar file for version 1.02 from here for your OS:

[Download Istio tar File](https://github.com/istio/istio/releases/tag/1.0.2)

* untar/unztip file

`cd path-to/istio-1.0.2/bin`

`export PATH=$PWD:$PATH`

* Download custom istio.yaml file for VMware Cloud PKS

`cd _path-to_/istio-1.0.2`

`mkdir yaml`

`cd yaml`


For Mac: `curl -O https://raw.githubusercontent.com/Boskey/Learn-ServiceMesh-Workshop/master/istio.yaml`

For Linux: `wget https://raw.githubusercontent.com/Boskey/Learn-ServiceMesh-Workshop/master/istio.yaml`


* Use kubectl to install Istio's custom resource definitions.

`cd path-to/istio-1.0.2`

`kubectl apply -f install/kubernetes/helm/istio/templates/crds.yaml`

* Create a namespace for Istio.

`kubectl create namespace istio-system `

* Deploy Istio to your Smart Cluster.

`kubectl apply -f yaml/istio.yaml`

* Verify that the necessary services are deployed.

`kubectl get svc -n istio-system`


With this, Istio has been configured and deployed on your Kubernetes cluster