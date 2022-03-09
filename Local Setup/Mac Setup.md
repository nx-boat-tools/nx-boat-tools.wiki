# Mac Environment Setup

🚩  NOTE: This setup is intended for testing purposes only. There are many alternatives to most of these steps that you're welcome to use instead.

## VS Code

https://code.visualstudio.com/download

## Dotnet

In order to use the Nx Boat Tools Dotnet plugin, a compatable version of the .Net SDK needs to be installed.

https://dotnet.microsoft.com/en-us/download

## Docker

In order to use the Nx Boat Tools Docker plugin, Docker needs to be installed.

https://docs.docker.com/desktop/mac/install/

## Homebrew

Several tools need to be installed and the easier way to do so is via Homebrew.

https://docs.brew.sh/Installation

### nvm

Open the terminal and run the following:

```shell

brew install nvm #install nvm

nvm version #should print the version installed without error
nvm -v #should output the nvm version installed

nvm install latest #this will install the latest version of node
nvm use newest #this will tell nvm to use the version we just installed
node -v #if everything worked correctly, we should get the node version without an error

```

### minikube

In the terminal, run the following:

```shell
choco install minikube #install minikube

minikube version #should print the version installed without error

minikube start #start up the minikube instance

#when you want to stop the minikube instance, run:
minikube stop
```

### kubectl

In the terminal, run the following:

```shell
brew install kubernetes-cli #install the kubernetes cli

kubectl version #should print Client Version

#Note: You may see an "Unable to connect to the server" error if minikube isn't running
```

### helm

In the terminal, run the following:

```shell
brew install kubernetes-helm #install helm

helm version #should print the version installed without error
```
