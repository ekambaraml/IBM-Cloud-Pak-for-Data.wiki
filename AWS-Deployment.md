# Deploying OpenShift in AWS Restricted and customer Network

![OpenShift Cluster](https://github.com/ekambaraml/IBM-Cloud-Pak-for-Data/blob/main/images/Screen%20Shot%202021-05-04%20at%201.04.46%20PM.png)

## 1.0 Account setup

  * 1.1 AWS Account setup

  * 1.2 RedHat Subscription

  * 1.3 Cloud Pak for Data entitlement



## 2.0 Bastion Host preparation

  * 2.1 Bastion Host

    This VM will be used installing openshift and cloud pak for data and running the openshift registry mirror for the installation. Configuration: 4 core, 16gb , 500GB disk with internet access


2.1 Getting the Installers

   * Download installer

     Download and extract the install program for your operating system and place the file in the directory where you will store the installation configuration files.
   ```
   wget https://mirror.openshift.com/pub/openshift-v4/clients/ocp/4.6.27/openshift-client-linux.tar.gz
   wget https://mirror.openshift.com/pub/openshift-v4/clients/ocp/4.6.27/openshift-install-linux.tar.gz
   ```
* Unpack and install
         
tar xvf openshift-client-linux.tar.gz
cp oc /usr/bin
cp kubectl /usr/bin

tar xvf openshift-install-linux.tar.gz



Pull secret
Download or copy your pull secret. The install program will prompt you for your pull secret during installation.

https://cloud.redhat.com/openshift/install/aws/installer-provisioned


      * Getting podman installed on Amazon linux
https://dev.to/leonards/building-container-image-in-aws-codebuild-with-buildah-8gk

2.0 Setup Registry mirror


## 3.0 Infrastructure provisioning

* 3.1 Networking
  * 3.1.1 VPC
  * 3.1.2 Subnets
  * 3.1.3 Security Groups and Roles
  * 3.1.4 Routes
  * 3.1.5 Gateway
  * 3.1.6 Loadbalancer

* 3.2 Bootstrap
* 3.3 Master
* 3.4 Worker Nodes


## 4.0 OpenShift Install

4.1 Cluster provisioning
4.2 Bootstrap de-provision


## 5.0 Persistent Storage

## 6.0 OpenShift Internal Registry setup

## 7.0 References