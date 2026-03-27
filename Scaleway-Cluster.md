Scaleway supports metal Edge Clusters that enable deployment of OpenNebula Hosts on bare-metal instances. Scaleway metal Provisions support KVM hypervisors.

## Scaleway Edge Cluster Implementation

An Edge Cluster in Scaleway creates the following resources:

* **Scaleway Elastic Metal Device**: Host to run Virtual Machines.
* **Scaleway VPC**: Isolated Virtual Network for all the deployed resources.
* **Scaleway Private Subnet**: Allows communication between VMs that are running on the provisioned Hosts.
* **Scaleway Internet Public Gateway**: Allows VMs to have public connectivity over the internet.

The network model is implemented in the following way:

* **Public Networking**: Relies on Elastic IPs from Scaleway and the IPAM driver from OpenNebula. When the Virtual Network is created in OpenNebula, the Elastic IPs are requested from Scaleway. Then, inside the Host, IP forwarding rules are applied so the VM can communicate over the public IP assigned by Scaleway.
* **Private Networking**: uses BGP-EVPN and VXLAN.

<p align="center" width="100%">
<img width="60%" alt="image" src="https://github.com/user-attachments/assets/d81afd8b-b7c9-4f0a-a3e5-761e379e284e" />
</p>

## OpenNebula Resources

The following resources, which are associated with each Edge Cluster, are created in OpenNebula:

1. **Cluster**: Containing all other resources.
2. **Hosts**: For each Scaleway Elastic Metal Device.
3. **Datastores**: Image and system datastores with SSH transfer manager using first instance as a replica.
4. **Virtual Network**: For public networking.
5. **Virtual Network Template**: For private networking.

## Creating a Scaleway Provision

### Prerequisites

To create a Provision in Scaleway, you must have a [Scaleway Provider](https://github.com/OpenNebula/oneform-registry/wiki/Scaleway-Provider) already created.

### Procedure

The following processes demonstrate how to create a Scaleway Provision in your OpenNebula installation. You can provision a Scaleway Cluster in three different ways:

* [With the Sunstone UI](#provisioning-a-scaleway-cluster-in-sunstone)
* [With the CLI](#provisioning-a-scaleway-cluster-with-the-cli)
* [With the API](#provisioning-a-scaleway-cluster-with-the-oneform-api)

## Provisioning a Scaleway Cluster in Sunstone

**Step 1.** Navigate to **Infrastructure -> Clusters** in the Sunstone sidebar:

<img width="80%" alt="image" src="https://github.com/user-attachments/assets/0f74be6d-0ac3-4b11-b272-cf04c1259435" />

**Step 2.** Click **Create** and select **Install a new Cloud Cluster**:

<img width="80%" alt="image" src="https://github.com/user-attachments/assets/f457847c-099d-4a31-980a-d3c4815215b3" />

<img width="80%" alt="image" src="https://github.com/user-attachments/assets/9f74fa57-ae7c-4a29-805d-4e7be11e3209" />

**Step 3.** Select your preferred Scaleway Provider and click **Next**:

<img width="80%" alt="image" src="https://github.com/user-attachments/assets/1aea159a-d8ed-4aca-88b9-7c9cf9d65966" />

**Step 4.** Enter a name for the Cluster in the **General** page and click **Next**:

<img width="80%" alt="image" src="https://github.com/user-attachments/assets/b116e483-a790-47e6-b803-4c3fa91c1347" />

**Step 5.** Select the type of deployment and click **Next**:

<img width="80%" alt="image" src="https://github.com/user-attachments/assets/171c4c8d-6e22-4cab-b31d-5c5665a70fd6" />

**Step 6.** Fill the **User Inputs** section to configure the Cluster and click **Next**:

<img width="80%" alt="image" src="https://github.com/user-attachments/assets/8eea0455-86b2-4d7a-8c29-f2dd823b1405" />

**Step 7.** Optionally you can add tags to help identify your Cluster in OpenNebula and Scaleway. Click **Finish** to start the Cluster deployment:

<img width="80%" alt="image" src="https://github.com/user-attachments/assets/1be7be18-3f5c-4500-9371-58d8f832f1f3" />

**Step 8.** You can observe the logs and the status of the Cluster deployment in the **Cluster Logs** view:

<img width="80%" alt="image" src="https://github.com/user-attachments/assets/b15b5845-af71-4958-ae60-772d1b78479e" />

**Step 9.** After reaching the RUNNING state, a full cloud Cluster is available, ready to operate:

<img width="80%" alt="image" src="https://github.com/user-attachments/assets/6902bc5b-ca16-4767-a998-f93112bde748" />

Now that you have created a Scaleway Cluster, learn how to [Manage your Provisioned Clusters](https://docs.opennebula.io/devel/product/cluster_provisioning/cluster_operations/provision_operations/).

## Provisioning a Scaleway Cluster with the CLI

Create a Scaleway Provision using the `oneprovision create <name> --provider-id <ID>` command, specifying `scaleway` as the Provider type and the ID of the associated Provider for this Provision (use `oneprovider list` to find the appropriate ID). This initiates an automated process in which OneForm prompts for all required input parameters and starts the deployment:

```bash
oneprovision create scaleway --provider-id 1
```
```default
There are some parameters that require user input.
  * (oneform_hosts) Number of instances to create [type: number, default: 1]
    > 1
  * (instance_type) Instance type [type: list: em_a115x_ssd]
    > 0
  * (instance_os_name) OS [type: list: ubuntu_2204, ubuntu_2404]
    0: ubuntu_2204
    1: ubuntu_2404

    Press enter for default (ubuntu_2204). Please type the selection number: 0
  * (instance_disk_size) Disk size in GB [type: number, min: 32, max: 1024]
    > 128
  * (instance_public_ips) Number of public IPs [type: number, min: 0, max: 5]
    > 1

ID: 1
```
After you have created the Provision, list all the existing Provisions using the `oneprovision list` command:

```bash
oneprovision list
```
```default
  ID USER     GROUP     NAME                  STATE            REGTIME
  1  oneadmin oneadmin  Scaleway SSH Cluster  RUNNING          06/05 10:52:29
```

To inspect the details of a specific Provision, use the `oneprovision show` command. The output displays information about the generated OpenNebula objects such as Hosts, datastores, and networks:

```bash
oneprovision show 1
```
```default
PROVISION 1 INFORMATION
ID                  : 1
NAME                : Scaleway SSH Cluster
DESCRIPTION         : It deploys a SSH cluster on Scaleway
USER                : oneadmin
GROUP               : oneadmin
STATE               : RUNNING
PROVIDER ID         : 1
REGISTRATION TIME   : 06/05 10:52:29

PERMISSIONS
OWNER               : um-
GROUP               : ---
OTHER               : ---

PROVISION VALUES
cidr_block          : 10.0.0.0/16
oneform_hosts       : 0
instance_disk_size  : 128
instance_os_name    : ubuntu_2204
instance_public_ips : 0
instance_type       : c5.metal

OPENNEBULA RESOURCES
CLUSTER
ID                  : 2
NAME                : Scaleway SSH Cluster

HOSTS
ID   NAME            RESOURCE_ID
3    3.74.216.118    i-006a01c592f849031

NETWORKS
ID   TYPE            NAME
6    vxlan           private_scaleway_network
7    elastic         public_scaleway_network

DATASTORES
ID   TYPE            NAME
101  system_ds       scaleway_system_ds
102  image_ds        scaleway_image_ds
```
Now that you have created a Scaleway Cluster, learn how to [Manage your Provisioned Clusters](https://docs.opennebula.io/devel/product/cluster_provisioning/cluster_operations/provision_operations/).

## Provisioning a Scaleway Cluster with the OneForm API

To create a new Scaleway Provision using the OneForm API, use the following example request, replacing the appropriate parameters for your Provision:

```bash
curl -X POST "https://oneform.example.server/api/v1/provisions" \
  -u "username:password" \
  -H "Content-Type: application/json" \
  -d '{
    "driver": "scaleway",
    "deployment_type": "ssh_cluster",
    "provider_id": 1,
    "user_inputs_values": {
      "oneform_hosts": 1,
      "instance_disk_size": 128,
      "instance_os_name": "ubuntu_2204",
      "instance_public_ips": 0,
      "instance_type": "em_a115x_ssd"
    },
    "name": "Scaleway Cluster",
    "description": "Provision in Scaleway"
  }'
```
<br>

For further details about the API, see the [OneForm API Reference](https://docs.opennebula.io/devel/product/integration_references/system_interfaces/oneform_api/).

Now that you have created a Scaleway Cluster, learn how to [Manage your Provisioned Clusters](https://docs.opennebula.io/devel/product/cluster_provisioning/cluster_operations/provision_operations/).
