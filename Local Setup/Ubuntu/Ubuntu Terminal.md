# Ubuntu Environment Setup - Terminal

🚩  NOTE: This setup is intended for testing purposes only. There are many alternatives to most of these steps that you're welcome to use instead.

## Docker Engine

https://docs.docker.com/engine/install/ubuntu/#installation-methods

## NVM

In the terminal, run the following:

```bash
curl https://raw.githubusercontent.com/creationix/nvm/master/install.sh | bash 
```

Close and reopen the terminal. Then run the following:

```bash
nvm version #should print the version installed without error
nvm -v #should output the nvm version installed

nvm install node #this will install the latest version of node
node -v #if everything worked correctly, we should get the node version without an error
```
## .Net SDK

https://docs.microsoft.com/en-us/dotnet/core/install/linux-ubuntu#2110-

## Helm

https://helm.sh/docs/intro/install/#from-apt-debianubuntu

## minikube

In the terminal, run the following:

```bash
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube_latest_amd64.deb
sudo dpkg -i minikube_latest_amd64.deb

minikube version #should print the version installed without error

minikube config set driver hyperv #tell minikube to always use hyper-v by default
minikube start #start up the minikube instance

#when you want to stop the minikube instance, run:
minikube stop
```

## kubectl

In the terminal, run the following:

```bash
sudo curl -fsSLo /usr/share/keyrings/kubernetes-archive-keyring.gpg https://packages.cloud.google.com/apt/doc/apt-key.gpg

echo "deb [signed-by=/usr/share/keyrings/kubernetes-archive-keyring.gpg] https://apt.kubernetes.io/ kubernetes-xenial main" | sudo tee /etc/apt/sources.list.d/kubernetes.list

sudo apt-get update
sudo apt-get install -y kubectl #install the kubernetes cli

kubectl version #should print Client Version

#Note: You may see an "Unable to connect to the server" error if minikube isn't running
```
