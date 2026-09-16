# Arsys Provider

An Arsys Provider will allow you to interact with your [Arsys Cloud infrastructure](https://www.arsys.net). Moreover, you can create different Arsys Providers to manage your deployments in several regions:   

* Spain
* France 
* North Germany
* South Germany  
* United Kingdom
* United States
 
It is possible to add zones by modifying the driver configuration. Learn more about how to modify or expand a driver behavior in [Adding New Zones](https://docs.opennebula.io/devel/product/integration_references/cloud_provider_driver_development/customizing_driver#adding-new-zones).

In order to define an Arsys Provider, you will need to get an `API KEY` in advance. Refer to the [Arsys support center](https://www.arsys.es/soporte#/articles/como-activar-la-clave-api----4f322f04-7a70-4747-9003-24b8d409af51) for further details.

To finally create an Arsys Provider, you can either use [the Sunstone UI](#creating-an-arsys-provider-in-sunstone), the [OneForm CLI](#creating-an-arsys-provider-using-the-oneform-cli) or the [OneForm API](#creating-an-arsys-provider-with-the-oneform-api).

## Creating an Arsys Provider in Sunstone

The procedure below describes how to create an Arsys Provider in your OpenNebula database and make it available for future provisioning operations in the Sunstone UI.

**Step 1**. Navigate to **Infrastructure -> Providers** in the Sunstone sidebar:

[<img width="60%" alt="create_provider_button" src="images/oneprovider/common/light/sunstone_navigation.png" />](images/oneprovider/common/light/sunstone_navigation.png)

**Step 2**. Click **Create**:

[<img width="60%" alt="create_provider_button" src="images/oneprovider/common/light/create_provider_button.png" />](images/oneprovider/common/light/create_provider_button.png)

**Step 3**. Select the Arsys OneForm driver and click **Next**:

[<img width="60%" alt="arsys_driver" src="images/oneprovider/arsys/create-arsys-provider-02.png" />](images/oneprovider/arsys/create-arsys-provider-02.png)

**Step 4**. In the **General** page enter a name and a description for the Provider, and then click **Next**:

[<img width="60%" alt="arsys_driver_name" src="images/oneprovider/arsys/create-arsys-provider-03.png" />](images/oneprovider/arsys/create-arsys-provider-03.png)

**Step 5**. In the **Connection Values** page enter the **API KEY** and the **datacenter** in which you will deploy your resources, then click **Finish**:

[<img width="60%" alt="arsys_driver_connection" src="images/oneprovider/arsys/create-arsys-provider-04.png" />](images/oneprovider/arsys/create-arsys-provider-04.png)

**Step 6**. Finally, in the **Providers** page your Arsys Provider will now be visible:

[<img width="60%" alt="arsys_driver_created" src="images/oneprovider/arsys/create-arsys-provider-05.png" />](images/oneprovider/arsys/create-arsys-provider-05.png)

[<img width="60%" alt="arsys_driver_details" src="images/oneprovider/arsys/create-arsys-provider-06.png" />](images/oneprovider/arsys/create-arsys-provider-06.png)

Now that you have created your Arsys Provider, refer to the next guide to [Provision an Arsys Edge Cluster](https://github.com/OpenNebula/oneform-registry/wiki/Arsys-Cluster).

## Creating an Arsys Provider using the OneForm CLI

Create an Arsys Provider using the `oneprovider create <ID>` command, specifying the external cloud Provider ID (`arsys` in this case). During instantiation, OneForm will prompt you to enter the required credentials and region.

```bash
oneprovider create arsys
```
```default
There are some parameters that require user input.
  * (token) Arsys API Key [type: string]
    ***************
  * (datacenter) Arsys datacenter [type: string]
    0: France
    1: Germany north
    2: Germany south
    3: Spain
    4: United Kingdom
    5: United States    

    Please type the selection number: 0

ID: 1
```

Once you have created the Provider, review its details using the `oneprovider show <ID>` command:

```bash
oneprovider show 1
```
```default
PROVIDER 1 INFORMATION
ID                  : 1
NAME                : Arsys
DESCRIPTION         : Provider for managing Arsys infrastructure
USER                : oneadmin
GROUP               : oneadmin
DRIVER              : arsys
VERSION             : 1.0.0
REGISTRATION TIME   : 09/14 09:00:30

PERMISSIONS
OWNER               : um-
GROUP               : ---
OTHER               : ---

CONNECTION VALUES
token          : ***************
datacenter     : Spain

ASSOCIATED PROVISIONS
IDS:                : --
```

Now that you have created your Arsys Provider, refer to the next guide to [Provision an Arsys Edge Cluster](https://github.com/OpenNebula/oneform-registry/wiki/Arsys-Cluster).

## Creating an Arsys Provider with the OneForm API

To create an Arsys Provider using the OneForm API, use the following example request, replacing the appropriate parameters:

```bash
curl -X POST "https://oneform.example.server/api/v1/providers" \
  -u "username:password" \
  -H "Content-Type: application/json" \
  -d '{
    "driver": "arsys",
    "connection_values": {
      "datacenter": "Spain",
      "token": "YOUR_API_KEY",
    },
    "name": "Arsys Provider",
    "description": "Provider for managing Arsys infrastructure"
  }'
```

For further details about the API, refer to the [OneForm API Reference](https://docs.opennebula.io/devel/product/integration_references/system_interfaces/oneform_api/).

Now that you have created your Arsys Provider, refer to the next guide to [Provision an Arsys Edge Cluster](https://github.com/OpenNebula/oneform-registry/wiki/Arsys-Cluster).
