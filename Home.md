`hvk8scluster` is a set of [PowerShell][ps] scripts for Windows 10 and Server 2016+. These scripts will configure your host computer and create a full-fat multi-node Kubernetes cluster which can be used much like a cloud providers.

Supported Features:
* 1 or mode nodes, networked with [Calico][calico]
* Block storage by [Rook/Ceph][rook]
* Load Balancer by [MetalLB][metallb]
* Ingress by [nginx][nginx]

When your cluster is up and running you can use standard Kubernetes tools like [kubectl][kubectl] and [Helm][helm] to check the status and install and manage applications.

[ps]:https://docs.microsoft.com/en-us/powershell/
[calico]:https://docs.projectcalico.org/getting-started/kubernetes/
[metallb]:https://metallb.universe.tf/
[rook]:https://rook.io/
[nginx]:https://github.com/kubernetes/ingress-nginx
[kubectl]:https://kubernetes.io/docs/tasks/tools/
[helm]:https://helm.sh/