# OneForm Driver Registry

Here you will find Provider drivers for provisioning OpenNebula Clusters across multiple cloud providers.

These Provider Drivers define the logic for interacting with 3rd-party cloud and bare-metal service end-points such as AWS, Equinix and Scaleway, abstracting the interaction with IaaS APIs to facilitate straighforward, automated provisioning of cloud Clusters with OneForm.  

To use the drivers to create Providers in OpenNebula follow the instructions in the following guides for your chosen cloud or bare-metal service provider:

* [[AWS|Amazon Web Services Provider]]
* [[Equinix|Equinix Provider]]
* [[Scaleway|Scaleway Provider]]

## Using the Drivers

To use the Provider drivers in an OpenNebula deployment you need to download the oneform-registry repository onto the server serving as the OpenNebula Front-end:

1. As the oneadmin user, clone the oneform-registry repository into the OneForm external drivers directory:

```bash
git -C /var/lib/one/oneform/drivers clone https://github.com/OpenNebula/oneform-registry.git
```

2. Then trigger a OneForm driver rescan:

```bash
oneform sync
```

After synchronization, OneForm will automatically detect the new providers and add them to the available driver catalog. You can check that running the oneform list command.

