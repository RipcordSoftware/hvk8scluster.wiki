`hvk8scluster` is a set of [PowerShell][ps] scripts for Windows 10 and Server 2016+. These scripts will configure your host computer and create a full-fat multi-node multi-OS Kubernetes cluster which can be used much like a cloud providers.

### Supported Features:
* Up to 10 Linux and/or 10 Windows nodes
* Networking with [Flannel][flannel] or [Calico][calico]
* Block, object and file storage by [Rook/Ceph][rook]
* Load Balancer by [MetalLB][metallb]
* Ingress by [nginx][nginx]

When your cluster is up and running you can use standard Kubernetes tools like [kubectl][kubectl] and [Helm][helm] to check the status and install and manage applications.

## What you'll need
You'll need a Windows computer with at least 16GB of RAM and 128GB disk space free. You'll also need administrator rights in order to install the Windows components we'll need to spin up the cluster.

You don't need a good handle on Kubernetes but it will help troubleshooting once you are up and running. All you need to do is follow the instructions in this wiki and you should be good.

Check out the [prerequisites](./Prerequisites) to get started.

[ps]:https://docs.microsoft.com/en-us/powershell/
[calico]:https://docs.projectcalico.org/getting-started/kubernetes/
[flannel]:https://github.com/flannel-io/flannel
[metallb]:https://metallb.universe.tf/
[rook]:https://rook.io/
[nginx]:https://github.com/kubernetes/ingress-nginx
[kubectl]:https://kubernetes.io/docs/tasks/tools/
[helm]:https://helm.sh/