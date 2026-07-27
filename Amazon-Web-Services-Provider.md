# Amazon Web Services Provider

An AWS Provider contains the credentials to interact with AWS and also defines the target region to deploy your Provisions. By default, OpenNebula comes with four pre-defined regions for the AWS Provider:

* Frankfurt (`eu-central-1`)
* London (`eu-west-1`)
* North Virginia (US) (`us-east-1`)
* North California (US) (`us-west-1`)

It is possible to add zones by modifying the driver configuration. Learn more about how to modify or expand a driver behavior in [Adding New Zones](https://docs.opennebula.io/devel/product/integration_references/cloud_provider_driver_development/customizing_driver#adding-new-zones).

To define an AWS Provider, specify the following information:

* **Credentials**: These are used to establish authorization with AWS. You must provide an `access_key` and a `secret_key`. Refer to  the [AWS Authentication Guide](https://docs.aws.amazon.com/powershell/latest/userguide/pstools-appendix-sign-up.html) for details.
* **Region**: This is the world location where the resources are going to be allocated. All available regions are [listed here](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.RegionsAndAvailabilityZones.html).
* **Instance Types and AMIs**: These define the capacity of the resources that are going to be deployed and the Amazon Machine Image (AMI) that will be used. The AMI dictates which operating system will be used.

There are three methods to create an AWS Provider:

* [With the Sunstone UI](#creating-an-aws-provider-in-sunstone)
* [With the CLI](#creating-an-aws-provider-using-the-oneform-cli)
* [With the API](#creating-an-aws-provider-with-the-oneform-api)

## Creating an AWS Provider in Sunstone

The procedure below describes how to create an AWS Provider in your OpenNebula database and make it available for future provisioning operations in the Sunstone UI.

**Step 1**. Navigate to **Infrastructure -> Providers** in the Sunstone sidebar:

<img width="60%" alt="image" src="https://github.com/user-attachments/assets/2674a122-c7de-4b0e-a6cb-d4c5cebf9594" />
<img width="60%" alt="image" alt="sunstone_navigation" src="https://github.com/user-attachments/assets/40870858-a98a-4e78-ae35-78c9fa320ac2" />

**Step 2**. Click **Create**:

<img width="60%" alt="image" src="https://github.com/user-attachments/assets/f1606ff3-f984-40aa-a57a-b7a6f340cf82" />
<img width="60%" alt="image" alt="create_provider_button" src="https://github.com/user-attachments/assets/8706b6be-76a4-48eb-b616-5abe258e4a53" />

**Step 3**. Select the AWS OneForm driver and click **Next**:

<img width="60%" alt="image" src="https://github.com/user-attachments/assets/df2ea933-ee2d-4529-9ba4-0a9627290491" />
<img width="60%" alt="image" alt="aws_driver" src="https://github.com/user-attachments/assets/dc0ff8c3-94d0-4b25-ae87-c24a6b6310c5" />

**Step 4**. In the **General** page a name for the Provider, and then click **Next**:

<img width="60%" alt="image" src="https://github.com/user-attachments/assets/90e76778-b6b2-4526-8819-f89937924527" />
<img width="60%" alt="image" alt="general_step" src="https://github.com/user-attachments/assets/4b1dba6f-1d8c-4605-8c47-9b496bcb4ff9" />

**Step 5**. In the **Connection Values** page enter the **Access Key** and **Secret Key**, then click **Finish**:

<img width="60%" alt="image" src="https://github.com/user-attachments/assets/12085af0-281d-45cd-809d-c4c9012e19f9" />
<img width="60%" alt="image" alt="aws_connection_values" src="https://github.com/user-attachments/assets/e7f877b1-c6b8-4902-b5f6-716168abf104" />

**Step 6**. Finally, in the **Providers** page your AWS Provider will now be visible:

<img width="60%" alt="image" src="https://github.com/user-attachments/assets/f1171b03-66a7-40c0-8c4b-7521f6b85bf3" />
<img width="60%" alt="image" alt="aws_provider" src="https://github.com/user-attachments/assets/eeae3ffb-a17b-4eac-ad3d-795a75aff46b" />

Now that you have created your AWS Provider, refer to the next guide to [Provision an AWS Edge Cluster](https://github.com/OpenNebula/oneform-registry/wiki/Amazon-Web-Services-Cluster).

## Creating an AWS Provider using the OneForm CLI

Create an AWS Provider using the `oneprovider create <ID>` command, specifying the external cloud Provider ID (`aws` in this case). During instantiation, OneForm will prompt you to enter the required AWS credentials and region.

```bash
oneprovider create aws
```
```default
There are some parameters that require user input.
  * (access_key) AWS Access Key [type: string]
    ***************
  * (secret_key) AWS Secret Key [type: string]
    ************************
  * (region) AWS Region [type: string]
    0: eu-central-1
    1: eu-west-1

    Press enter for default (eu-central-1). Please type the selection number: 0

ID: 1
```

Once you have created the Provider, review its details using the `oneprovider show <ID>` command:

```bash
oneprovider show 1
```
```default
PROVIDER 1 INFORMATION
ID                  : 1
NAME                : AWS
DESCRIPTION         : Amazon Web Services
USER                : oneadmin
GROUP               : oneadmin
DRIVER              : aws
VERSION             : 1.0.0
REGISTRATION TIME   : 06/05 09:00:30

PERMISSIONS
OWNER               : um-
GROUP               : ---
OTHER               : ---

CONNECTION VALUES
access_key          : ***************
secret_key          : ************************
region              : eu-central-1

ASSOCIATED PROVISIONS
IDS:                : --
```

Now that you have created your AWS Provider, refer to the next guide to [Provision an AWS Edge Cluster](https://github.com/OpenNebula/oneform-registry/wiki/Amazon-Web-Services-Cluster).

## Creating an AWS Provider with the OneForm API

To create an AWS Provider using the OneForm API, use the following example request, replacing the appropriate parameters:

```bash
curl -X POST "https://oneform.example.server/api/v1/providers" \
  -u "username:password" \
  -H "Content-Type: application/json" \
  -d '{
    "driver": "aws",
    "connection_values": {
      "region": "us-east-1",
      "access_key": "YOUR_AWS_ACCESS_KEY",
      "secret_key": "YOUR_AWS_SECRET_KEY"
    },
    "name": "My AWS Provider",
    "description": "Provider for AWS infrastructure in us-east-1"
  }'
```

For further details about the API, refer to the [OneForm API Reference](https://docs.opennebula.io/devel/product/integration_references/system_interfaces/oneform_api/).

Now that you have created your AWS Provider, refer to the next guide to [Provision an AWS Edge Cluster](https://github.com/OpenNebula/oneform-registry/wiki/Amazon-Web-Services-Cluster).
