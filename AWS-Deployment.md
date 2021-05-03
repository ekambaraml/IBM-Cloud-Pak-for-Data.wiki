# Deploying OpenShift, Cloud Pak for Data on Azure Cloud


Requirements:

The deployment sets up the following as shown in the diagram.

* A highly available architecture that spans one or three Availability Zones.
* A VPC configured with public and private subnets according to AWS best practices, to provide you with your own virtual network on AWS.
* In the public subnets:
* Managed network address translation (NAT) gateways to allow outbound internet access for resources in the private subnets.
* A bootstrap server Amazon Elastic Compute Cloud (Amazon EC2) instance that also serves as a bastion host to allow inbound Secure Shell (SSH) access to EC2 instances in private subnets.
* In the private subnets:
* OCP master instances up to three Availability Zones
* OpenShift Container Platform (OCP) compute nodes.
* Elastic Block Storage disks that are mounted on the compute nodes for container persistent data.
* A Classic Load Balancer spanning the public subnets for accessing Cloud Pak for Data from a web browser. Internet traffic to this load balancer is only permitted from ContainerAccessCIDR.
* A Network Load Balancer spanning the public subnets for accessing the OCP master instances. Internet traffic to this load balancer is only permitted from RemoteAccessCIDR.
* A Network Load Balancer spanning the private subnets for routing internal OpenShift application programming interface (API) traffic to the OCP master instances.
* Amazon Route 53 as your public Domain Name System (DNS) for resolving domain names of the IBM Cloud Pak for Data management console and applications deployed on the cluster.


***

Name | Type |Network | count | Details|
-----|------|---------|-------|--------|
VPC | Network | All | 1 | Virtual Private Cloud |
NAT | Ne
***

1. VPC

Public Subnet
Nat Gateways