Here you will find Provider drivers for provisioning OpenNebula Clusters across multiple cloud providers.

These Provider drivers define the logic for interacting with 3rd-party cloud and bare-metal service end-points such as AWS, Equinix and Scaleway, abstracting the interaction with IaaS APIs to facilitate straighforward, automated provisioning of cloud Clusters with OneForm.  

## Using the Drivers

To use the Provider drivers in an OpenNebula deployment you need to download the oneform-registry repository onto the server hosting the OpenNebula Front-end:

1. As the oneadmin user, clone the oneform-registry repository into the OneForm external drivers directory:

```bash
git -C /var/lib/one/oneform/drivers clone https://github.com/OpenNebula/oneform-registry.git
```

2. Then trigger a OneForm driver rescan:

```bash
oneform sync
```

After synchronization, OneForm will automatically detect the new Provider drivers and add them to the available driver catalog. You can check that running the `oneform list` command.

After you have installed the driver for your preferred cloud provider, follow the instructions in the following guides to create a Provider for the relevant IaaS service:

* [[Amazon Web Services|Amazon Web Services Provider]]
* [[Scaleway|Scaleway Provider]]
* [[i3Dnet|I3Dnet Provider]]

## Developing or Customizing Drivers

If a driver doesn't already exist in this repository for your preferred cloud or bare-metal service provider, you can develop your own drivers or customize existing ones to fit your needs. 

Please consult the documentation on the OpenNebula website for:

* [Developing drivers](https://docs.opennebula.io/devel/product/integration_references/cloud_provider_driver_development/creating_driver/)
* [Customizing drivers](https://docs.opennebula.io/devel/product/integration_references/cloud_provider_driver_development/customizing_driver/)
