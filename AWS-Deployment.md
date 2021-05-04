# Deploying OpenShift




### 1. Getting the Installers


     On Bastion Host

       Download and extract the install program for your operating system and place the file in the directory where you will store the installation configuration files.



       wget https://mirror.openshift.com/pub/openshift-v4/clients/ocp/4.6.27/openshift-client-linux.tar.gz
       wget https://mirror.openshift.com/pub/openshift-v4/clients/ocp/4.6.27/openshift-install-linux.tar.gz

       * Unpack and install
         
         tar xvf openshift-client-linux.tar.gz
         cp oc /usr/bin
         cp kubectl /usr/bin

         tar xvf openshift-install-linux.tar.gz





      * Pull secret
        Download or copy your pull secret. The install program will prompt you for your pull secret during installation.

        https://cloud.redhat.com/openshift/install/aws/installer-provisioned


      * Getting podman installed on Amazon linux
        sudo curl -L -o /etc/yum.repos.d/devel:kubic:libcontainers:stable.repo https://download.opensuse.org/repositories/devel:/kubic:/libcontainers:/stable/CentOS_7/devel:kubic:libcontainers:stable.repo
        sudo yum -y install yum-plugin-copr

