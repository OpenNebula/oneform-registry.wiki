# i3Dnet Provider

An i3Dnet Provider contains the credentials to interact with i3Dnet and also defines the target region to deploy your Provisions. By default, OpenNebula comes with one pre-defined region for the i3Dnet Provider:

* Europe - Rotterdam

It is possible to add zones by modifying the driver configuration. Learn more about how to modify or expand a driver behavior in [Adding New Zones](https://docs.opennebula.io/devel/product/integration_references/cloud_provider_driver_development/customizing_driver#adding-new-zones).

To define an i3Dnet Provider, specify the following information:

* **Credentials**: These are used to establish authorization with i3Dnet. You must provide an `i3dnet_api_key`. Refer to  the [i3Dnet Authentication Guide](https://docs.i3d.net/game-hosting/overview/apiv3-authentication) for details.
* **Region**: This is the world location where the resources are going to be allocated. All available regions are [listed here](https://docs.i3d.net/compute/flexmetal/api#id-2.-location).

There are three methods to create an i3Dnet Provider:

* [With the Sunstone UI](#creating-an-i3Dnet-provider-in-sunstone)
* [With the CLI](#creating-an-i3Dnet-provider-using-the-oneform-cli)
* [With the API](#creating-an-i3Dnet-provider-with-the-oneform-api)

## Creating an i3Dnet Provider in Sunstone

The procedure below describes how to create an i3Dnet Provider in your OpenNebula database and make it available for future provisioning operations in the Sunstone UI.

**Step 1**. Navigate to **Infrastructure -> Providers** in the Sunstone sidebar:

<img width="80%" alt="image" src="https://github.com/user-attachments/assets/2674a122-c7de-4b0e-a6cb-d4c5cebf9594" />

**Step 2**. Click **Create**:

<img width="80%" alt="image" src="https://github.com/user-attachments/assets/f1606ff3-f984-40aa-a57a-b7a6f340cf82" />

**Step 3**. Select the i3Dnet OneForm driver and click **Next**:

<img width="80%" alt="image" src="https://github.com/user-attachments/assets/7036d523-214c-4130-8d44-82f76ad1bfb0" />

**Step 4**. In the **General** page a name for the Provider, and then click **Next**:

<img width="80%" alt="select the i3dnet driver" src="https://github.com/user-attachments/assets/90e76778-b6b2-4526-8819-f89937924527" />

**Step 5**. In the **Connection Values** page enter the **i3Dnet API Key**, then click **Finish**:

<img width="80%" alt="image" src="https://github.com/user-attachments/assets/a5fcd772-d1ab-49e8-84fc-869d5bdc5894" />

**Step 6**. Finally, in the **Providers** page your i3Dnet Provider will now be visible:

<img width="80%" alt="image" src="https://github.com/user-attachments/assets/24646616-9cbf-4d9c-ad50-12f621bb9f7e" />

Now that you have created your i3Dnet Provider, refer to the next guide to [Provision an i3Dnet Edge Cluster](https://github.com/OpenNebula/oneform-registry/wiki/i3Dnet-Cluster).

## Creating an i3Dnet Provider using the OneForm CLI

Create an i3Dnet Provider using the `oneprovider create <ID>` command, specifying the external cloud Provider ID (`i3dnet` in this case). During instantiation, OneForm will prompt you to enter the required i3Dnet credentials and region.

```bash
oneprovider create i3dnet
```
```default
There are some parameters that require user input.
  * (i3dnet_api_key) API key for i3D.net [type: string]
    ********************
  * (region) Region for i3D.net [type: string]
    0: EU: Rotterdam

    Press enter for default (EU: Rotterdam). Please type the selection number: 0

ID: 1
```

Once you have created the Provider, review its details using the `oneprovider show <ID>` command:

```bash
oneprovider show 1
```
```default
PROVIDER 1 INFORMATION
ID                  : 1
NAME                : i3Dnet
DESCRIPTION         : i3Dnet cloud provider
USER                : oneadmin
GROUP               : oneadmin
DRIVER              : i3dnet
VERSION             : 1.0.0
REGISTRATION TIME   : 04/09 12:17:41

PERMISSIONS
OWNER               : um-
GROUP               : ---
OTHER               : ---

CONNECTION VALUES
i3dnet_api_key      : ********************
region              : EU: Rotterdam

ASSOCIATED PROVISIONS
IDS:                : --
```

Now that you have created your i3Dnet Provider, refer to the next guide to [Provision an i3Dnet Edge Cluster](https://github.com/OpenNebula/oneform-registry/wiki/i3Dnet-Cluster).

## Creating an i3Dnet Provider with the OneForm API

To create an i3Dnet Provider using the OneForm API, use the following example request, replacing the appropriate parameters:

```bash
curl -X POST "https://oneform.example.server/api/v1/providers" \
  -u "username:password" \
  -H "Content-Type: application/json" \
  -d '{
    "driver": "i3dnet",
    "connection_values": {
      "region": "EU: Rotterdam",
      "i3dnet_api_key": "YOUR_I3DNET_API_KEY"
    },
    "name": "My i3Dnet Provider",
    "description": "Provider for i3Dnet infrastructure"
  }'
```

For further details about the API, refer to the [OneForm API Reference](https://docs.opennebula.io/devel/product/integration_references/system_interfaces/oneform_api/).

Now that you have created your i3Dnet Provider, refer to the next guide to [Provision an i3Dnet Edge Cluster](https://github.com/OpenNebula/oneform-registry/wiki/i3Dnet-Cluster).
