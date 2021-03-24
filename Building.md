## Virtual Switch
__Requires: [Hyper-V](./Prerequisites#Hyper-V)__

We need to add a new [virtual switch][hyper-v-switch] to Hyper-V for our Kubernetes network. The network will contain the control plane, nodes and load balancer through which you will be able to access your installed applications.

From an Administrator PowerShell console run the `src\hyper-v\install-k8s-nat.ps1` script.

Hyper-V will now have a new switch (aka network) which you can check in the Hyper-V Manager by clicking `Virtual Switch Manager` in the Actions pane. The image below shows the new Kubernetes virtual switch.

[[/images/hyper-v/Virtual Switch Manager.png|Hyper-V Switch Manager showing the Kubernetes switch]]

If you look in Windows Network Connections you will see the new Kubernetes network has appeared. It should be using the subnet `172.31.0.0/24`.

[[/images/hyper-v/Windows Network Connections.png|Windows Network Connections showing the Kubernetes network]]

## Debian Preseed ISOs
__Requires: [WSL](./Prerequisites#WSL)__

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Phasellus dictum sit amet justo pellentesque vestibulum. Morbi ut enim at diam egestas laoreet. Sed tristique laoreet ipsum, nec convallis lectus rhoncus in. Cras iaculis magna non accumsan finibus. Etiam vulputate porta tellus dapibus rhoncus. Suspendisse posuere tempus enim sit amet venenatis. Nullam nec purus tincidunt, ultrices lorem nec, consectetur lacus. In at nunc a nisl commodo bibendum. Suspendisse sit amet arcu ultricies, vestibulum orci placerat, tristique lectus. Nullam a lacinia massa, at gravida felis. Duis accumsan, mi ut iaculis gravida, sem arcu placerat nisl, at cursus purus erat in lorem. Sed vehicula, lorem ac mollis auctor, sapien leo faucibus purus, eget consectetur nulla dui nec mauris.

## DHCP/DNS Server
__Requires: [Virtual Switch](#virtual-switch), [Preseed](#debian-preseed-isos)__

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Phasellus dictum sit amet justo pellentesque vestibulum. Morbi ut enim at diam egestas laoreet. Sed tristique laoreet ipsum, nec convallis lectus rhoncus in. Cras iaculis magna non accumsan finibus. Etiam vulputate porta tellus dapibus rhoncus. Suspendisse posuere tempus enim sit amet venenatis. Nullam nec purus tincidunt, ultrices lorem nec, consectetur lacus. In at nunc a nisl commodo bibendum. Suspendisse sit amet arcu ultricies, vestibulum orci placerat, tristique lectus. Nullam a lacinia massa, at gravida felis. Duis accumsan, mi ut iaculis gravida, sem arcu placerat nisl, at cursus purus erat in lorem. Sed vehicula, lorem ac mollis auctor, sapien leo faucibus purus, eget consectetur nulla dui nec mauris.

## VM Template
__Requires: [DHCP/DNS](#dhcpdns-server)__

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Phasellus dictum sit amet justo pellentesque vestibulum. Morbi ut enim at diam egestas laoreet. Sed tristique laoreet ipsum, nec convallis lectus rhoncus in. Cras iaculis magna non accumsan finibus. Etiam vulputate porta tellus dapibus rhoncus. Suspendisse posuere tempus enim sit amet venenatis. Nullam nec purus tincidunt, ultrices lorem nec, consectetur lacus. In at nunc a nisl commodo bibendum. Suspendisse sit amet arcu ultricies, vestibulum orci placerat, tristique lectus. Nullam a lacinia massa, at gravida felis. Duis accumsan, mi ut iaculis gravida, sem arcu placerat nisl, at cursus purus erat in lorem. Sed vehicula, lorem ac mollis auctor, sapien leo faucibus purus, eget consectetur nulla dui nec mauris.

## Cluster
__Requires: [Template](#vm-template)__

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Phasellus dictum sit amet justo pellentesque vestibulum. Morbi ut enim at diam egestas laoreet. Sed tristique laoreet ipsum, nec convallis lectus rhoncus in. Cras iaculis magna non accumsan finibus. Etiam vulputate porta tellus dapibus rhoncus. Suspendisse posuere tempus enim sit amet venenatis. Nullam nec purus tincidunt, ultrices lorem nec, consectetur lacus. In at nunc a nisl commodo bibendum. Suspendisse sit amet arcu ultricies, vestibulum orci placerat, tristique lectus. Nullam a lacinia massa, at gravida felis. Duis accumsan, mi ut iaculis gravida, sem arcu placerat nisl, at cursus purus erat in lorem. Sed vehicula, lorem ac mollis auctor, sapien leo faucibus purus, eget consectetur nulla dui nec mauris.

[hyper-v-switch]:https://docs.microsoft.com/en-us/windows-server/virtualization/hyper-v-virtual-switch/hyper-v-virtual-switch