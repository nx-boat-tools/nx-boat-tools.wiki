# Windows Environment Setup - End-User

🚩  NOTE: This setup is intended for testing purposes only. There are many alternatives to most of these steps that you're welcome to use instead.

## VS Code

https://code.visualstudio.com/Download

## NVM

- Download `nvm-setup.zip` from the assets of the latest release of nvm-windows:

https://github.com/coreybutler/nvm-windows/releases

- Unzip the archive and run `nvm-setup.exe`. Say yes to the security prompt and work your way through the intallation wizard.

- Open an Admin PowerShell and run the following:

```powershell
nvm version #should print the version installed without error
nvm -v #should output the nvm version installed

nvm install latest #this will install the latest version of node
nvm use newest #this will tell nvm to use the version we just installed
node -v #if everything worked correctly, we should get the node version without an error
```

## .Net SDK

In order to use the Nx Boat Tools Dotnet plugin, a compatable version of the .Net SDK needs to be installed.

https://dotnet.microsoft.com/en-us/download

## Docker

In order to use the Nx Boat Tools Docker plugin, Docker needs to be installed.

https://docs.docker.com/desktop/windows/install/

## Chocolatey

In order to use the Nx Boat Tools Helm plugin, several tools need to be installed and the easier way to do so is via Chocolatey.

https://chocolatey.org/install

### minikube

Open an Admin PowerShell and run the following:

```powershell
choco install minikube #install minikube

minikube version #should print the version installed without error

minikube config set driver hyperv #tell minikube to always use hyper-v by default
minikube start #start up the minikube instance

#when you want to stop the minikube instance, run:
minikube stop
```

### kubectl

Open an Admin PowerShell and run the following:

```powershell
choco install kubernetes-cli #install the kubernetes cli

kubectl version #should print Client Version

#Note: You may see an "Unable to connect to the server" error if minikube isn't running
```

### helm

Open an Admin PowerShell and run the following:

```powershell
choco install kubernetes-helm #install helm

helm version #should print the version installed without error
```
