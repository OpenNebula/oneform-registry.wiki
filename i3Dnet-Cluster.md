i3Dnet Edge Clusters provisioned through OneForm support KVM-based deployments. These clusters run on [i3Dnet FlexMetal](https://docs.i3d.net/compute#flexmetal) instances and are fully integrated with OpenNebula’s virtualization and storage layers.

i3Dnet Provisions offer an SSH-based Storage Cluster configuration, which uses the [OpenNebula Local Storage Datastore](https://docs.opennebula.io/devel/product/cluster_configuration/storage_system/local_ds/) to provision both system and image datastores.

## i3Dnet Edge Cluster Implementation

Provisioning an Edge Cluster in i3Dnet creates an i3Dnet FlexMetal instance, which acts as the host for running Virtual Machines.

The network model is implemented in the following way:

* **Public Networking**: Currently not available for i3Dnet clusters. This functionality is pending future support, as i3Dnet does not yet expose API capabilities for the dynamic allocation of floating IPs.
* **Private Networking**: Uses BGP-EVPN and VXLAN.

<p align="center" width="100%">
<a href="images/oneprovision/i3dnet/i3dnet_deployment.png"><img width="60%" alt="i3dnet_deployment" src="images/oneprovision/i3dnet/i3dnet_deployment.png" /></a>
</p>

## OpenNebula Resources

The following resources, which are associated with each i3Dnet Edge Cluster, are created in OpenNebula:

1. **Cluster**: Contains all other resources
2. **Hosts**: For each i3Dnet FlexMetal instance
3. **Datastores**: Image and system datastores with SSH transfer manager.
5. **Private Virtual Network**: For private networking within VMs

## Creating an i3Dnet Provision

### Prerequisites

To create a Provision in i3Dnet, you must have an [i3Dnet Provider](https://github.com/OpenNebula/oneform-registry/wiki/i3Dnet-Provider) already created.

### Procedure

The following processes demonstrate how to create an i3Dnet Provision in your OpenNebula installation. You can provision an i3Dnet Cluster in three different ways:

* [With the Sunstone UI](#provisioning-an-i3Dnet-cluster-in-sunstone)
* [With the CLI](#provisioning-an-i3Dnet-cluster-with-the-cli)
* [With the API](#provisioning-an-i3Dnet-cluster-with-the-oneform-api)

## Provisioning an i3Dnet Cluster in Sunstone

**Step 1.** Navigate to **Infrastructure -> Clusters** in the Sunstone sidebar:

[<img width="80%" alt="sunstone_navigation" src="images/oneprovision/common/light/sunstone_navigation.png" />](images/oneprovision/common/light/sunstone_navigation.png)

**Step 2.** Click **Create** and select the **Install a new Cloud Cluster**:

[<img width="80%" alt="create_cluster_button" src="images/oneprovision/common/light/create_cluster_button.png" />](images/oneprovision/common/light/create_cluster_button.png)

[<img width="80%" alt="cloud_cluster_button" src="images/oneprovision/common/light/cloud_cluster_button.png" />](images/oneprovision/common/light/cloud_cluster_button.png)

**Step 3.** Select your preferred i3Dnet Provider and click **Next**:

[<img width="80%" alt="i3dnet_provider" src="images/oneprovision/i3dnet/light/i3dnet_provider.png" />](images/oneprovision/i3dnet/light/i3dnet_provider.png)

**Step 4.** Enter a name for the Cluster in the **General** page and click **Next**:

[<img width="80%" alt="general_step" src="images/oneprovision/common/light/general_step.png" />](images/oneprovision/common/light/general_step.png)

**Step 5.** Select the type of deployment and click **Next**:

[<img width="80%" alt="deployment_types_step" src="images/oneprovision/i3dnet/light/deployment_types_step.png" />](images/oneprovision/i3dnet/light/deployment_types_step.png)

**Step 6.** Fill the **User Inputs** section to configure the Cluster and click **Next**:

[<img width="80%" alt="user_inputs_step" src="images/oneprovision/i3dnet/light/user_inputs_step.png" />](images/oneprovision/i3dnet/light/user_inputs_step.png)

**Step 7.** Optionally you can add tags to help identify your Cluster in OpenNebula and i3Dnet. Click **Finish** to start the Cluster deployment:

[<img width="80%" alt="tags_step" src="images/oneprovision/common/light/tags_step.png" />](images/oneprovision/common/light/tags_step.png)

**Step 8.** You can observe the logs and the status of the Cluster deployment in the **Cluster Logs** view:

[<img width="80%" alt="i3dnet_cluster_logs" src="images/oneprovision/i3dnet/light/i3dnet_cluster_logs.png" />](images/oneprovision/i3dnet/light/i3dnet_cluster_logs.png)

**Step 9.** After reaching the RUNNING state, a full cloud Cluster is available, ready to operate:

[<img width="80%" alt="i3dnet_cluster" src="images/oneprovision/i3dnet/light/i3dnet_cluster.png" />](images/oneprovision/i3dnet/light/i3dnet_cluster.png)

Now that you have created an i3Dnet Cluster, learn how to [Manage your Provisioned Clusters](https://docs.opennebula.io/devel/product/cluster_provisioning/cluster_operations/provision_operations/).

## Provisioning an i3Dnet Cluster with the CLI

Create an i3Dnet Provision with the `oneprovision create <name> --provider-id <ID>` command, specifying `i3dnet` as the Provider type and the ID of the associated Provider for this Provision (use `oneprovider list` to find the appropriate ID). This initiates an automated process in which OneForm prompts for all required input parameters then starts the deployment:

```bash
oneprovision create i3dnet --provider-id 1
```
```default
There are some parameters that require user input.
  * (oneform_hosts) Number of instances to create [type: number]
    Press enter for default (1). Enter a number (1 to 10): 1  
  * (instance_type) Instance type to use for the instance [type: string]
    0: bm7.std.8

    Press enter for default (bm7.std.8). Please type the selection number: 0
  * (instance_os_name) Operating system to use for the instance [type: string]
    0: ubuntu-2404-lts

    Press enter for default (ubuntu-2404-lts). Please type the selection number: 0
  * (oneform_tags) Value of the tags to assign to the instance [type: map(string)]
    Press enter for default ({}). Enter KEY=VALUE pairs separated by commas: ENV=DEV,COMPANY=ACME

ID: 1
```

After you have created the Provision, list all the existing Provisions using the `oneprovision list` command:

```bash
oneprovision list
```
```default
ID USER     GROUP    NAME                  STATE            REGTIME
1  oneadmin oneadmin i3Dnet SSH Cluster    RUNNING          04/09 12:42:03
```

To inspect the details of a specific Provision, run the `oneprovision show <ID>` command. The output displays information about the generated OpenNebula objects such as hosts, datastores, and networks:

```bash
oneprovision show 1
```
```default
PROVISION 1 INFORMATION
ID                  : 1
NAME                : i3Dnet SSH Cluster
DESCRIPTION         : It deploys a SSH cluster on i3Dnet
USER                : oneadmin
GROUP               : oneadmin
STATE               : RUNNING
PROVIDER ID         : 1
REGISTRATION TIME   : 04/09 12:42:03

PERMISSIONS
OWNER               : um-
GROUP               : ---
OTHER               : ---

PROVISION VALUES
oneform_hosts       : 1
instance_os_name    : ubuntu-2404-lts
instance_type       : bm7.std.8

OPENNEBULA RESOURCES
CLUSTER
ID                  : 2
NAME                : i3Dnet SSH Cluster

HOSTS
ID   NAME            RESOURCE_ID
3    31.204.128.19   019d6de1-14ec-7082-b7c0-26ff9a3e4732

NETWORKS
ID   TYPE            NAME
6    vxlan           private_i3dnet_network

DATASTORES
ID   TYPE            NAME
101  system_ds       i3dnet_system_ds
102  image_ds        i3dnet_image_ds
```

Now that you have created an i3Dnet Cluster, learn how to [Manage your Provisioned Clusters](https://docs.opennebula.io/devel/product/cluster_provisioning/cluster_operations/provision_operations/).

## Provisioning an i3Dnet Cluster with the OneForm API

```bash
curl -X POST "https://oneform.example.server/api/v1/provisions" \
  -u "username:password" \
  -H "Content-Type: application/json" \
  -d '{
    "driver": "i3dnet",
    "deployment_type": "ssh_cluster",
    "provider_id": 1,
    "user_inputs_values": {
      "oneform_hosts": 1,
      "instance_os_name": "ubuntu-2404-lts",
      "instance_type": "bm7.std.8"
    },
    "name": "i3Dnet Cluster",
    "description": "Provision in i3Dnet"
  }'
```
<br>

For further details about the API, see the [OneForm API Reference](https://docs.opennebula.io/devel/product/integration_references/system_interfaces/oneform_api/).

Now that you have created an i3Dnet Cluster, learn how to [Manage your Provisioned Clusters](https://docs.opennebula.io/devel/product/cluster_provisioning/cluster_operations/provision_operations/).
