# Deploying OpenShift in AWS Restricted and customer Network

![OpenShift Cluster](https://github.com/ekambaraml/IBM-Cloud-Pak-for-Data/blob/main/images/Screen%20Shot%202021-05-04%20at%201.04.46%20PM.png)

## 1.0 Account setup

  * 1.1 AWS Account setup

  * 1.2 RedHat Subscription

  * 1.3 Cloud Pak for Data entitlement



## 2.0 Bastion Host preparation

  * 2.1 Bastion Host

    This VM will be used installing openshift and cloud pak for data and running the openshift registry mirror for the installation. Configuration: 4 core, 16gb , 1000GB disk with internet access
     ```
     Create Security Group to control access
     # aws ec2 create-security-group --group-name bastion-home-sg --description "Security Group rules for Bastion Host"

     ; Allow ssh(port 22) access
     # aws ec2 authorize-security-group-ingress --group-name bastion-home-sg  --protocol tcp --port 22 --cidr 0.0.0.0/0

     ; Create Key pair and list
     # aws ec2 create-key-pair --key-name cx-eu-key --query 'KeyMaterial' --output text > cx-eu-key.pem
     # aws ec2 describe-key-pairs --key-name "cx-eu-key"

     # Find AWS Linux2 AMI id
     # aws ec2 describe-images --owners amazon --filters 'Name=name,Values=amzn2-ami-hvm-2.0.????????-x86_64-gp2' 'Name=state,Values=available' --output json | jq -r '.Images | sort_by(.CreationDate) | last(.[]).ImageId'

    ; Create Instance
    # aws ec2 run-instances --image-id ami-0d8e27447ec2c8410 --count 1 --security-group-ids _sg-09a0e01a9c94cde4f_  --instance-type c5.xlarge --key-name cx-eu-key --subnet-id <subnet-id>
    # aws ec2 describe-instances
    # aws ec2 create-tags --resources i-01add53a0b447ea7b --tags Key=Name,Value=cx-bastion
    # chmod 600 /root/.ssh/cx-eu-key.pem
    # ssh -i ~/.ssh/cx-eu-key.pem  ec2-user@<ip address>


    ; Attach volume to an instance
    # aws ec2 create-volume --volume-type gp2 --size 1000  --availability-zone  eu-west-2c
    # aws ec2 attach-volume --volume-id vol-0dcb8be4e0b3679d8 --instance-id i-01add53a0b447ea7b --device /dev/xvdb
    
    ; login to ec2 instance and mount the volume
    # sudo mkfs -t xfs /dev/nvme1n1
    # sudo mkdir /data
    # sudo mount /dev/nvme1n1 /data
    # df -h

    ; Stop and terminate the Bastion
    # aws ec2 stop-instances --instance-ids <i-1234567890abcdef0>
    # aws ec2 terminate-instances --instance-ids <i-1234567890abcdef0>
    ```


  * 2.2 Getting the Installers

     Download and extract the install program for your operating system and place the file in the directory where you will store the installation configuration files.
     ```
     ; Login to the bastion host
     # ssh -i ~/.ssh/cx-eu-key.pem  ec2-user@<ip-address>

     ; Download OCP 4.6.27 installer and cli
     # wget https://mirror.openshift.com/pub/openshift-v4/clients/ocp/4.6.27/openshift-client-linux.tar.gz
     # wget https://mirror.openshift.com/pub/openshift-v4/clients/ocp/4.6.27/openshift-install-linux.tar.gz
 
     ; Unpack and install
         
     # tar xvf openshift-client-linux.tar.gz
     # cp oc /usr/bin
     # oc version
       Client Version: 4.6.27

     # cp kubectl /usr/bin
     # kubectl  version
       Client Version: version.Info{Major:"1", Minor:"19", GitVersion:"v1.19.0", 
       GitCommit:"7eec1ed62a6d1df3da17e9cf43782141093829a7", GitTreeState:"clean", BuildDate:"2021-04-22T19:35:31Z", 
       GoVersion:"go1.15.7", Compiler:"gc", Platform:"linux/amd64"}


     # tar xvf openshift-install-linux.tar.gz
     # ./openshift-install  version
       ./openshift-install 4.6.27
      built from commit c47fb1296122a601bc578b9251ba1fb3c7dd4fd1
      release image quay.io/openshift-release-dev/ocp-release@sha256:63545e67cc2af126e289de269ad59940e072af68f4f0cb9c37734f5374afeb60

     ```
  * 2.3 Download the OCP pull secrets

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