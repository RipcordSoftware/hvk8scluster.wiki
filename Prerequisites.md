## Windows

### Version
You will need a Windows 10 or Windows Server 2016+ computer, ideally running the most recent service revision. You will need administrator rights in order make system changes and install required software.

### PowerShell
Windows ships with the PowerShell console which we will use to run scripts to configure your computer before we can start to install Kubernetes. By default PowerShell will not run scripts from the internet, we need to change this setting in order to run the PS1 files in this project. Open a PowerShell console and run the following script:
```ps1
Set-ExecutionPolicy -ExecutionPolicy Unrestricted -Scope CurrentUser
```
When prompted accept the change.

> The PowerShell console window is very basic. Microsoft have released [Terminal][msterm] which is a much better option. You can download and install it from [here][msterm-download].

### SSH
The latest version of Windows ships with `ssh` which we'll need to create the cluster. You can make sure it is installed opening a PowerShell console window as Administrator and running:
```ps1
Add-WindowsCapability -Online -Name OpenSSH.Client*
```
If you haven't already got a [public/private key pair][ssh-keypair] we'll need to create that now, otherwise skip to the next section.

In a PowerShell console window run the following:
```bash
ssh-keygen
```
When prompted accept all the default options.

### Git
Git is a source control tool, it is needed to create a copy of this project's repository on your computer. Download and install git from [here][git]. You can accept all the default options with the exception of line endings, you should change that option to `Checkout as-is, commit as-is` as shown below:

[[/images/git/installer-line-endings.png|Git installer line endings]]

> If you already have git installed you will need to change the setting from the PowerShell console, run: `git config --global core.autocrlf false`

You can now safely clone the project repository. Open a PowerShell window and execute:
```ps1
git clone https://github.com/RipcordSoftware/hvk8scluster.git
```
The repository will be cloned into the current console directory. If this is not the correct place you can move it using Windows Explorer.

> [Visual Studio Code][vscode] is a great developer editing tool which makes working with git repositories and PowerShell script files much easier. You can install it on your system for a better overview of the project and all its files.

## Hyper-V
Lorem ipsum dolor sit amet, consectetur adipiscing elit. Phasellus dictum sit amet justo pellentesque vestibulum. Morbi ut enim at diam egestas laoreet. Sed tristique laoreet ipsum, nec convallis lectus rhoncus in. Cras iaculis magna non accumsan finibus. Etiam vulputate porta tellus dapibus rhoncus. Suspendisse posuere tempus enim sit amet venenatis. Nullam nec purus tincidunt, ultrices lorem nec, consectetur lacus. In at nunc a nisl commodo bibendum. Suspendisse sit amet arcu ultricies, vestibulum orci placerat, tristique lectus. Nullam a lacinia massa, at gravida felis. Duis accumsan, mi ut iaculis gravida, sem arcu placerat nisl, at cursus purus erat in lorem. Sed vehicula, lorem ac mollis auctor, sapien leo faucibus purus, eget consectetur nulla dui nec mauris.

## WSL
Lorem ipsum dolor sit amet, consectetur adipiscing elit. Phasellus dictum sit amet justo pellentesque vestibulum. Morbi ut enim at diam egestas laoreet. Sed tristique laoreet ipsum, nec convallis lectus rhoncus in. Cras iaculis magna non accumsan finibus. Etiam vulputate porta tellus dapibus rhoncus. Suspendisse posuere tempus enim sit amet venenatis. Nullam nec purus tincidunt, ultrices lorem nec, consectetur lacus. In at nunc a nisl commodo bibendum. Suspendisse sit amet arcu ultricies, vestibulum orci placerat, tristique lectus. Nullam a lacinia massa, at gravida felis. Duis accumsan, mi ut iaculis gravida, sem arcu placerat nisl, at cursus purus erat in lorem. Sed vehicula, lorem ac mollis auctor, sapien leo faucibus purus, eget consectetur nulla dui nec mauris.

[msterm]:https://www.howtogeek.com/673729/heres-why-the-new-windows-10-terminal-is-amazing/
[msterm-download]:https://github.com/microsoft/terminal/releases
[ssh-keypair]:https://www.ssh.com/ssh/public-key-authentication
[git]:https://git-scm.com/
[vscode]:https://code.visualstudio.com/