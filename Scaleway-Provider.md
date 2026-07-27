# Scaleway Provider

A Scaleway Provider defines the credentials to authorize interaction with the [Scaleway Cloud Service](https://www.scaleway.com/) and also the target location to deploy Provisions. By default, OpenNebula comes with three pre-defined Scaleway Providers in the following regions:

* France - Paris (PAR-1)
* Netherlands - Amsterdam (NL-AMS-1 )
* Poland - Warsaw (PL-WAW-3)

It is possible to add zones by modifying the driver configuration. Learn more about customizing the driver's behavior to [Add New Zones](https://docs.opennebula.io/devel/product/integration_references/cloud_provider_driver_development/customizing_driver#adding-new-zones).

To define a Scaleway Provider, specify the following information:

* **Credentials**: Used to interact with the remote Provider. The `access_key`, `secret_key` and `project_id` are required. Create or retrieve the required keys through the [Scaleway API](https://www.scaleway.com/en/docs/identity-and-access-management/iam/how-to/create-api-keys//).
* **Zone**: The world location where the resources will be deployed. All available zones are [listed here](https://www.scaleway.com/en/docs/console/account/reference-content/products-availability/).
* **Offers and OS**: Defines the capacity of the resources that will be deployed and the operating system to be installed on them.

There are three methods to create a Scaleway Provider:

* [With the Sunstone UI](#creating-a-scaleway-provider-in-sunstone)
* [With the CLI](#creating-a-scaleway-provider-using-the-oneform-cli)
* [With the API](#creating-a-scaleway-provider-with-the-oneform-api)

## Creating a Scaleway Provider in Sunstone

The procedure below describes how to create a Scaleway Provider in your OpenNebula database and make it available for future provisioning operations in the Sunstone UI.

**Step 1**. Navigate to **Infrastructure -> Providers** in the Sunstone sidebar:

[<img width="60%" alt="sunstone_navigation" src="images/oneprovider/common/light/sunstone_navigation.png" />](images/oneprovider/common/light/sunstone_navigation.png)

**Step 2**. Click **Create**:

[<img width="60%" alt="create_provider_button" src="images/oneprovider/common/light/create_provider_button.png" />](images/oneprovider/common/light/create_provider_button.png)

**Step 3**. Select the Scaleway OneForm driver and click **Next**:

[<img width="60%" alt="scaleway_driver" src="images/oneprovider/scaleway/light/scaleway_driver.png" />](images/oneprovider/scaleway/light/scaleway_driver.png)

**Step 4**. In the **General** page a name for the Provider, and then click **Next**:

[<img width="60%" alt="general_step" src="images/oneprovider/common/light/general_step.png" />](images/oneprovider/common/light/general_step.png)

**Step 5**. In the **Connection Values** page, enter the **Access Key**, **Secret Key** and **Project ID** and click **Finish**:

[<img width="60%" alt="scaleway_connection_values" src="images/oneprovider/scaleway/light/scaleway_connection_values.png" />](images/oneprovider/scaleway/light/scaleway_connection_values.png)

**Step 6**. Finally, in the **Providers** page your Scaleway Provider will now be visible:

[<img width="60%" alt="scaleway_provider" src="images/oneprovider/scaleway/light/scaleway_provider.png" />](images/oneprovider/scaleway/light/scaleway_provider.png)

Now that you have created your Scaleway Provider, refer to the next guide to [Provision a Scaleway Edge Cluster](https://github.com/OpenNebula/oneform-registry/wiki/Scaleway-Cluster).

## Creating a Scaleway Provider using the OneForm CLI

Create an Scaleway Provider using the `oneprovider create <ID>` command, specifying the external cloud Provider ID (`scaleway` in this case). During instantiation, OneForm will prompt you to enter the required Scaleway credentials and region.

```bash
oneprovider create scaleway
```
```default
There are some parameters that require user input.
  * (access_key) Scaleway Access Key [type: string]
    ***************
  * (secret_key) Scaleway Secret Key [type: string]
    ************************
  * (project_id) Scaleway Project ID [type: string]
    *******************
  * (region) Scaleway Region [type: string]
    0: fr-par
    1: nl-ams
    2: pl-waw

    Press enter for default (fr-par). Please type the selection number: 0
  * (zone) Scaleway Zone [type: string]
    0: fr-par-1
    1: fr-par-2
    2: fr-par-3

    Press enter for default (fr-par-1). Please type the selection number: 2

ID: 1
```

Once you have created the Provider, review its details using the `oneprovider show <ID>` command:

```bash
oneprovider show 1
```
```default
PROVIDER 1 INFORMATION
ID                  : 1
NAME                : Scaleway
DESCRIPTION         : Scaleway Bare Metal Provider
USER                : oneadmin
GROUP               : oneadmin
DRIVER              : scaleway
VERSION             : 1.0.0
REGISTRATION TIME   : 06/05 10:09:44

PERMISSIONS
OWNER               : um-
GROUP               : ---
OTHER               : ---

CONNECTION VALUES
access_key          : ***************
secret_key          : ************************
project_id          : *****************
region              : fr-par
zone                : fr-par-2

ASSOCIATED PROVISIONS
IDS:                : --
```


Now that you have created your Scaleway Provider, refer to the next guide to [Provision a Scaleway Edge Cluster](https://github.com/OpenNebula/oneform-registry/wiki/Scaleway-Cluster).

## Creating a Scaleway Provider with the OneForm API

To create a Scaleway Provider using the OneForm API, use the following example request, replacing the appropriate parameters:

To create a Scaleway Provider using the OneForm API, use the following example request, replacing the appropriate parameters:
```bash
curl -X POST "https://oneform.example.server/api/v1/providers" \
  -u "username:password" \
  -H "Content-Type: application/json" \
  -d '{
    "driver": "equinix",
    "connection_values": {
      "region": "fr-par",
      "zone": "fr-par-2",
      "access_key": "YOUR_SCALEWAY_AUTH_TOKEN",
      "secret_key": "YOUR_SCALEWAY_SECRET_KEY",
      "project_id": "YOUR_SCALEWAY_PROJECT_ID"
    },
    "name": "My Scaleway Provider",
    "description": "Provider for Scaleway infrastructure in Paris"
  }'
```

For further details about the API, refer to the [OneForm API Reference](https://docs.opennebula.io/devel/product/integration_references/system_interfaces/oneform_api/).

Now that you have created your Scaleway Provider, refer to the next guide to [Provision an Scaleway Edge Cluster](https://github.com/OpenNebula/oneform-registry/wiki/Scaleway-Cluster).
