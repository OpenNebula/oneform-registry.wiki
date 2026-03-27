AWS Edge Clusters provisioned through OneForm support KVM-based deployments. These clusters run on bare-metal EC2 instances and are fully integrated with OpenNebula’s virtualization and storage layers.

AWS Provisions offer an SSH-based Storage Cluster configuration, which uses the [OpenNebula Local Storage Datastore]({{% relref "product/cluster_configuration/storage_system/local_ds/" %}}) to provision both system and image datastores.

## AWS Edge Cluster Implementation

Provisioning an Edge Cluster in AWS creates the following resources:

* **AWS Instance**: Host to run Virtual Machines.
* **AWS VPC**: An isolated Virtual Network for all the deployed resources. There are some limits in the number of VPCs that can be requested by the user. For more details, refer to [Amazon VPC Quotas](https://docs.aws.amazon.com/vpc/latest/userguide/amazon-vpc-limits.html).
* **AWS Subnet**: Enables communication among VMs that are running on the provisioned Hosts.
* **AWS Internet Gateway**: Enables VMs to have public connectivity over the internet.
* **AWS Security Group**: Enables custom security rules to allow only specific traffic to the VMs. By default all traffic is allowed. 

The network model is implemented in the following way:

* **Public Networking**: Relies on Elastic IPs from AWS and the IPAM driver from OpenNebula. When you create a Virtual Network in OpenNebula, the Elastic IPs are requested from AWS. IP forwarding rules are applied within the Host such that the VM communicates over the public IP assigned by AWS. There are limits to the number of Elastic IPs that can be requested. Refer to [Elastic IP address quota](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/elastic-ip-addresses-eip.html#using-instance-addressing-limit) for more information.
* **Private Networking**: Uses BGP-EVPN and VXLAN.

<img align="center" width="60%" alt="aws_deployment" src="https://github.com/user-attachments/assets/4408095d-62c4-49da-970d-97f37f2ae4e3" />

