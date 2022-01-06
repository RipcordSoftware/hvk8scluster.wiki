## Virtual Switch
__Requires: [Hyper-V](./Prerequisites#Hyper-V)__

We need to add a new [virtual switch][hyper-v-switch] to Hyper-V for our Kubernetes network. The network will contain the control plane, nodes and load balancer through which you will be able to access your installed applications.

From an Administrator PowerShell console run the `src\hyper-v\install-k8s-nat.ps1` script.

Hyper-V will now have a new switch (aka network) which you can check in the Hyper-V Manager by clicking `Virtual Switch Manager` in the Actions pane. The image below shows the new Kubernetes virtual switch.

[[/images/hyper-v/Virtual Switch Manager.png|Hyper-V Switch Manager showing the Kubernetes switch]]

If you look in Windows Network Connections you will see the new Kubernetes network has appeared. It should be using the subnet `172.31.0.0/24`.

[[/images/hyper-v/Windows Network Connections.png|Windows Network Connections showing the Kubernetes network]]

## Preseed ISOs
`hvk8scluster` takes standard Debian and Windows ISO files and customizes them with the software required to run Kubernetes. The Debian ISO is included in the `hvk8scluster` repository, the Windows Server ISO must be downloaded directly from Microsoft.

### Debian
__Requires: [WSL](./Prerequisites#WSL)__

Debian 10 is used as a DHCP/DNS server and the control plane/node base image. We will build two images from [preseed][debian-preseed] configuration files, these can be found in `src/hyper-v/debian-image`. Start a PowerShell command prompt window and run the following:

```pwsh
cd src/hyper-v/debian-image
.\build.ps1 preseed-dhcp-dns.cfg
.\build.ps1 preseed-hvk8s.cfg
```

The `build.ps1` script launches the WSL/Ubuntu distribution you have previously installed and then creates custom ISO files which we will use to create our VMs on Hyper-V.

> The preseed ISO images are written to `bin/isos` under the repository root directory. They are excluded from source control via the `.gitignore` file.

### Windows
__Requires: [WSL](./Prerequisites#WSL)__

Windows Server [Core][windows-server-core] is included in the standard Windows Server ISO that you must download from Microsoft if you wish to run Windows nodes in Kubernetes. `hvk8scluster` updates the ISO adding software required to run Kubernetes on Windows (e.g Docker, kubelet, etc).

Before downloading the Windows Server ISO check the default [version][windows-server-default-version] required by `hvk8scluster`. You can use a different version of the ISO file if required. The ISO file must be placed in the `src/iso` directory. Start a PowerShell command prompt window and run the following:

```pwsh
cd src/hyper-v/win-image
.\build.ps1
```

> The preseed ISO images are written to `bin/isos` under the repository root directory. They are excluded from source control via the `.gitignore` file.

## DHCP/DNS Server
__Requires: [Virtual Switch](#virtual-switch), [Preseed](#preseed-isos)__

The Hyper-V virtual network provides NAT services for our Kubernetes nodes but it does not provide DHCP or DNS services. We therefore need to create a VM on the virtual network to provide those services. Execute the following in a PowerShell command prompt window:

```pwsh
cd src/hyper-v
.\install-dhcp-dns-vm.ps1 -removeVm -removeVhd
```

The command should run as follows:

[![asciicast](https://asciinema.org/a/UnjjUazEQQOpr6DpIjwsRx1uR.svg)](https://asciinema.org/a/UnjjUazEQQOpr6DpIjwsRx1uR?autoplay=1)

> The `-removeVm` and `-removeVhd` arguments remove any VM or disk artifacts from previous cluster installs. If you system is clean you don't need them, however it is good idea to include them
> in this script and elsewhere to make sure you get a fresh VM or image build.

## VM Templates
`hvk8scluster` uses VM [template][hyper-v-template] images to speed up the process of cluster building. The images are built from the preseed ISOs created in previous sections. If you have not created the ISO images you should do so now.

### Debian
__Requires: [DHCP/DNS](#dhcpdns-server), [Preseed](#preseed-isos)__

With an active DHCP/DNS server and a bootable preseed image we can create the VM template image which is the base image for our clusters control plane and worker nodes. Run the following script:

```pwsh
cd src/hyper-v
.\build-k8s-vm-template.ps1 -removeVhd -removeVm -removeVmTemplate
```

The command should run as follows:

[![asciicast](https://asciinema.org/a/wNMCQ8rMDGtrbknJS0j0ei1KA.svg)](https://asciinema.org/a/wNMCQ8rMDGtrbknJS0j0ei1KA?autoplay=1)

### Windows
__Requires: [DHCP/DNS](#dhcpdns-server), [Preseed](#preseed-isos)__

With an active DHCP/DNS server and a bootable preseed image we can create the Windows VM template image which is the base image for our clusters worker nodes. Run the following script:

```pwsh
cd src/hyper-v
.\build-k8s-win-vm-template.ps1 -removeVhd -removeVm -removeVmTemplate
```

## Cluster
__Requires: [Template](#vm-templates)__

Lorem ipsum dolor sit amet, consectetur adipiscing elit. Phasellus dictum sit amet justo pellentesque vestibulum. Morbi ut enim at diam egestas laoreet. Sed tristique laoreet ipsum, nec convallis lectus rhoncus in. Cras iaculis magna non accumsan finibus. Etiam vulputate porta tellus dapibus rhoncus. Suspendisse posuere tempus enim sit amet venenatis. Nullam nec purus tincidunt, ultrices lorem nec, consectetur lacus. In at nunc a nisl commodo bibendum. Suspendisse sit amet arcu ultricies, vestibulum orci placerat, tristique lectus. Nullam a lacinia massa, at gravida felis. Duis accumsan, mi ut iaculis gravida, sem arcu placerat nisl, at cursus purus erat in lorem. Sed vehicula, lorem ac mollis auctor, sapien leo faucibus purus, eget consectetur nulla dui nec mauris.

[![asciicast](https://asciinema.org/a/jiS7BBeM8hyazbC6sF4Pg9Iz7.svg)](https://asciinema.org/a/jiS7BBeM8hyazbC6sF4Pg9Iz7?autoplay=1)

[hyper-v-switch]:https://docs.microsoft.com/en-us/windows-server/virtualization/hyper-v-virtual-switch/hyper-v-virtual-switch
[hyper-v-template]:https://docs.microsoft.com/en-us/system-center/vmm/library-vm-templates?view=sc-vmm-2019
[debian-preseed]:https://wiki.debian.org/DebianInstaller/Preseed
[windows-server-core]:https://docs.microsoft.com/en-us/windows-server/administration/server-core/what-is-server-core
[windows-server-default-version]:https://github.com/RipcordSoftware/hvk8scluster/blob/main/src/hyper-v/win-image/build.sh#L4