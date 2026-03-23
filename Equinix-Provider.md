# Equinix Provider

An Equinix Provider contains the credentials to interact with [Equinix](https://www.equinix.com/) hardware resources and also defines the location to deploy your Provisions. By default, OpenNebula comes with four pre-defined Providers in the following regions:

* Amsterdam (Netherlands)
* Parsippany (NJ, US)
* Tokyo (Japan)
* California (US)

It is possible to add zones by modifying the driver configuration. Learn more about customizing the driver's behavior to [Add New Zones](https://docs.opennebula.io/devel/product/integration_references/cloud_provider_driver_development/customizing_driver#adding-new-zones).

To define a new Equinix Provider, specify the following information:

* **Credentials**: Authorizes interaction with the remote Provider. You need to provide the `token` and `project` objects derived through the [Equinix API](https://docs.equinix.com/equinix-api/).
* **Facility**: This defines the world location where the resources will be deployed. Check the available [Equinix facilities](https://www.equinix.com/data-centers/).
* **Plans and OS**: Defines the capacity of the resources that will be deployed and the operating system installed on them.

There are three methods to create an Equinix Provider:

* [With the Sunstone UI](#creating-an-equinix-provider-in-sunstone)
* [With the CLI](#creating-an-equinix-provider-using-the-oneform-cli)
* [With the API](#creating-an-equinix-provider-with-the-oneform-api)

## Creating an Equinix Provider in Sunstone

The procedure below describes how to create an Equinix Provider in your OpenNebula database and make it available for future provisioning operations in the Sunstone UI.

**Step 1**. Navigate to **Infrastructure -> Providers** in the Sunstone sidebar:

<img width="60%" alt="image" src="https://github.com/user-attachments/assets/2674a122-c7de-4b0e-a6cb-d4c5cebf9594" />

**Step 2**. Click **Create**:

<img width="60%" alt="image" src="https://github.com/user-attachments/assets/f1606ff3-f984-40aa-a57a-b7a6f340cf82" />

**Step 3**. Select the Equinix OneForm driver and click **Next**:

<img width="60%" alt="image" src="https://github.com/user-attachments/assets/28fdbbae-6811-4ef0-ae1e-0ac5ba4ef84d" />

**Step 4**. In the **General** page a name for the Provider, and then click **Next**:

<img width="60%" alt="image" src="https://github.com/user-attachments/assets/90e76778-b6b2-4526-8819-f89937924527" />

**Step 5**. In the **Connection Values** page enter the **Auth Token** and **Project ID**, then click **Finish**:

<img width="60%" alt="image" src="https://github.com/user-attachments/assets/39c8a81f-3360-40aa-8f59-fb68f999d952" />

**Step 6**. Finally, in the Providers page your Equinix Provider will now be visible:

<img width="60%" alt="image" src="https://github.com/user-attachments/assets/2c859bfb-ef16-48aa-818e-d8d8484fb9bb" />

Now that you have created your Equinix Provider, refer to the next guide to [Provision an Equinix Edge Cluster](https://docs.opennebula.io/devel/product/cloud_cluster_provisioning/cloud_cluster_provisions/equinix_cluster/).

## Creating an Equinix Provider using the OneForm CLI

Create an Equinix Provider using the `oneprovider create <ID>` command, and specifying `equinix` as the external cloud provider ID. During instantiation, OneForm will prompt you to enter the required Equinix credentials and region.

```bash
oneprovider create equinix
```
```default
There are some parameters that require user input.
  * (auth_token) Equinix Auth Token [type: string]
    *************************
  * (project_id) Equinix Project ID [type: string]
    ***************
  * (region) Equinix Region [type: string]
    0: am
    1: ty
    2: sv
    4: ny

    Press enter for default (am). Please type the selection number: 0

ID: 1
```
Once you have created the Provider, review its details using the `oneprovider show <id>` command:

```bash
oneprovider show 1
```
```default
PROVIDER 1 INFORMATION
ID                  : 1
NAME                : Equinix
DESCRIPTION         : Equinix Metal Cloud
USER                : oneadmin
GROUP               : oneadmin
DRIVER              : equinix
VERSION             : 1.0.0
REGISTRATION TIME   : 06/05 09:00:00

PERMISSIONS
OWNER               : um-
GROUP               : ---
OTHER               : ---

CONNECTION VALUES
auth_token          : *************************
project_id          : ***************
region              : am

ASSOCIATED PROVISIONS
IDS:                : --
```

Now that you have created your Equinix Provider, refer to the next guide to [Provision an Equinix Edge Cluster](https://docs.opennebula.io/devel/product/cloud_cluster_provisioning/cloud_cluster_provisions/equinix_cluster/).

## Creating an Equinix Provider with the OneForm API

To create an Equinix Provider using the OneForm API, use the following example request, replacing the appropriate parameters:
```bash
curl -X POST "https://oneform.example.server/api/v1/providers" \
  -u "username:password" \
  -H "Content-Type: application/json" \
  -d '{
    "driver": "equinix",
    "connection_values": {
      "region": "am",
      "auth_token": "YOUR_EQUINIX_AUTH_TOKEN",
      "project_id": "YOUR_EQUINIX_PROJECT_ID"
    },
    "name": "My Equinix Provider",
    "description": "Provider for Equinix infrastructure in Amsterdam"
  }'
```

For further details about the API, refer to the [OneForm API Reference](https://docs.opennebula.io/devel/product/integration_references/system_interfaces/oneform_api/).

Now that you have created your Equinix Provider, refer to the next guide to [Provision an Equinix Edge Cluster](https://docs.opennebula.io/devel/product/cloud_cluster_provisioning/cloud_cluster_provisions/equinix_cluster/).

## Known Issues

### Insufficient Capacity on Equinix Metal

When there is not enough hardware available at a selected Equinix Metal facility for a given machine type, you will receive the following error message:

```default
The facility ams1 has no provisionable c3.small.x86 servers matching your criteria
```

To resolve this issue, either select a different node type or Equinix Metal Provider. You can check the current capacity status using the [Equinix Metal API](https://docs.equinix.com/api-catalog/metalv1/).
